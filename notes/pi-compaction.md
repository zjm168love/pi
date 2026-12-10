# PI 源码学习笔记：Context 压缩（Compaction）核心机制

> **核心一句话**：PI 压缩时走**同一个普通对话 API**，把旧对话清洗后配上**内置模板**发给大模型**一次性填完**；返回后只做**底线检查**（防截断、防乱调工具，不死板校验排版），最后由**程序自动补上精确的读写文件清单**入库。

---

## 1. 调用机制：没有单独的压缩 API

- **复用常规接口**：PI 没有对接任何大模型厂商的私有压缩接口，而是直接调用常规对话补全接口（`completeSimple` / `streamFn`），确保跨模型、跨厂商通用。
- **单次独立请求**：压缩时构造一条独立的单轮请求（1 条 `system` + 1 条 `user`），且**不传工具定义**，从源头避免模型调工具。
- **关闭缓存写入（`cacheRetention: "none"`）**：Prompt Cache 写入通常额外计费，而压缩输入是一次性的、不会复用，关缓存可避免白花写入费。
- **调用次数**：绝大多数情况下只调用 **1 次** LLM 一次性填完所有栏目；仅当单轮超长对话被拦腰切开（Split Turn）且前面还有更早历史时，才调用 **2 次**（历史摘要 + 当前轮前半段摘要，再合并）。

---

## 2. 压缩全流程与窗口变化

### 2.1 压缩调用与质检全流程

```mermaid
flowchart TD
    A["触发压缩<br/>剩余约 1.6 万 tokens 自动触发 / 手动 /compact"] --> B["确定切分点<br/>倒序保留最近约 2 万 tokens 原样不动"]
    B --> C["提取待压缩的较早历史"]

    C --> D["输入清洗<br/>1. 拍平为纯文本剧本<br/>2. 剥离 thinking 块<br/>3. 长工具输出截断至 2000 字"]
    C --> E["程序级文件追踪<br/>扫描工具调用，累积读写文件清单"]

    F["若有旧摘要<br/>放入 previous-summary 增量更新"] -.-> G
    D --> G["调用同一个普通对话 API<br/>System Prompt + User Prompt（含模板）<br/>关闭缓存写入 · 不传工具"]

    G --> H{"底线质检"}
    H -- "报错 / 被长度截断 / 乱调工具" --> I["直接作废不入库<br/>瞬态断流自动重试"]
    H -- "正常结束且为纯文本" --> J["LLM 一次性填好的 6 栏摘要"]

    E --> K["程序在末尾硬拼<br/>read-files / modified-files"]
    J --> K
    K --> L["写入 CompactionEntry<br/>下次请求用摘要替代旧历史"]
```

### 2.2 压缩前后的上下文窗口对比

```mermaid
flowchart LR
    subgraph Before ["压缩前"]
        direction LR
        B1["较早对话历史"] --- B2["切分点<br/>绝不落在工具结果上"]
        B2 --- B3["最近对话<br/>默认保留约 2 万 tokens"]
    end

    subgraph After ["压缩后发给模型的上下文"]
        direction LR
        A1["系统提示词"] --> A2["结构化摘要 + 文件清单<br/>替代较早历史"]
        A2 --> A3["最近对话（原样保留）<br/>工具调用与结果成对完整"]
    end

    B1 -- "压缩为工作交接单" --> A2
    B3 -- "无缝衔接" --> A3
```

---

## 3. Prompt 设计：System / User 与内置模板

### 3.1 System Prompt vs User Prompt

- **权重关系**：**System > User**。规则冲突时模型优先听 System。
- **分工原则**：
  - **System Prompt**（立规矩、定人设）：锁死“摘要助手”身份，明确禁止续聊、禁止回答历史问题，防止历史对话里的指令把模型带偏。
  - **User Prompt**（喂材料、给工单）：放动态数据（历史剧本、旧摘要）和本次要填的模板骨架。

### 3.2 内置模板位置与内容

| 角色 / 用途 | 源码文件 | 常量名 | 说明 |
| :--- | :--- | :--- | :--- |
| System Prompt | `packages/coding-agent/src/core/compaction/utils.ts` | `SUMMARIZATION_SYSTEM_PROMPT` | 禁止续聊，只输出结构化摘要 |
| 首次压缩模板 | `packages/coding-agent/src/core/compaction/compaction.ts` | `SUMMARIZATION_PROMPT` | 固定 6 栏工作交接单 |
| 增量更新模板 | `packages/coding-agent/src/core/compaction/compaction.ts` | `UPDATE_SUMMARIZATION_PROMPT` | 携带 `<previous-summary>` 增量合并 |
| 超长单轮前缀 | `packages/coding-agent/src/core/compaction/compaction.ts` | `TURN_PREFIX_SUMMARIZATION_PROMPT` | 3 栏精简模板，总结被切开的单轮前半段 |

**System Prompt 原文**：
```text
You are a context summarization assistant. Your task is to read a conversation between a user and an AI assistant, then produce a structured summary following the exact format specified.

Do NOT continue the conversation. Do NOT respond to any questions in the conversation. ONLY output the structured summary.
```

**User Prompt 拼装结构**：
```text
<conversation>
[User]: ...
[Assistant]: ...
[Assistant tool calls]: read(path="...")
[Tool result]: （超过 2000 字头部截断）
</conversation>

<!-- 二次及以上压缩时插入 -->
<previous-summary>
上一次的摘要内容...
</previous-summary>

The messages above are a conversation to summarize. Create a structured context checkpoint summary that another LLM will use to continue the work.

Use this EXACT format:

## Goal
## Constraints & Preferences
## Progress (### Done / ### In Progress / ### Blocked)
## Key Decisions
## Next Steps
## Critical Context

Keep each section concise. Preserve exact file paths, function names, and error messages.

<!-- 手动 /compact 附带指令时追加 -->
Additional focus: ...
```

> 注：模板是源码里写死的常量（软约束，非 JSON Schema），不能通过配置文件直接修改，如需自定义需通过扩展钩子 `session_before_compact` 拦截接管。

---

## 4. Response 填充、检查与程序兜底

### 4.1 Response 填充（谁填什么）

| 内容 | 负责人 | 时机 |
| :--- | :--- | :--- |
| `<conversation>` 历史剧本、`<previous-summary>` 旧摘要 | **PI 程序** | 发送给 LLM 前 |
| `Additional focus` 额外关注点（可选） | **用户** | `/compact` 手动输入 |
| `Goal` / `Progress` / `Key Decisions` / `Next Steps` 等 6 栏正文 | **LLM 模型** | 1 次调用全部填完 |
| `<read-files>` / `<modified-files>` 读写文件清单 | **PI 程序** | 质检通过后硬拼到末尾 |

### 4.2 返回后检查（底线质检）

PI 的质检原则是**“严查完整性与合法性，不死板校验 Markdown 排版”**：

- **严格检查（命中直接作废，不入库）**：
  1. 请求返回错误（`error`）；
  2. 撞到输出上限被半路截断（`length`），防止半截摘要污染后续会话；
  3. 越权返回了工具调用（`toolCall`）；
  4. 生成内容为空。
- **故意不检查**：
  - 不用正则校验输出是否一字不差包含 6 个标题。因为摘要的读者是**下一轮的 LLM**而非死板解析器，只要内容完整无截断，微小的格式差异不影响继续工作。

### 4.3 程序兜底（确定性文件追踪）

- 大模型总结长历史时容易漏记读过、改过哪些文件。
- PI 直接用代码扫描待压缩消息中的 `read` / `write` / `edit` 工具调用记录（并跨多次压缩持续累积），质检通过后把 `<read-files>` 和 `<modified-files>` 确定性地拼在摘要末尾，保证关键文件足迹 100% 准确。
