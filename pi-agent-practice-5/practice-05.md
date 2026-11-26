# 实践 05｜Pi Agent 源码泛读与功能定位

- 姓名：王晨
- 学号：2430250631
- 小组组织：`applerere`
- 小组仓库：<https://github.com/applerere/pi-hunnu-2026>
- 源码提交：`c3cc91632d0a1950fb122605b190233f2aa0006e`
- 实验日期：2026-11-26

> 说明：下文函数名与行号均以本仓库提交 `c3cc916…` 为准；若你的副本行号不同，请按函数名搜索。

## A. 单轮交互与工具调用

### A.1 实验设置

在工作目录创建 `handoff.txt`，内容两行：

```text
待办：补充 README 的启动说明
启动命令：npm run demo -- --profile river-731
```

`river-731` 为本组随机标识。启动本地构建的 Pi 后，在新会话输入（提问中不透露命令）：

```text
请用 read 工具读取当前目录的 handoff.txt，原样告诉我待办和启动命令。
```

Pi 实际调用了 `read`，并把文件内容原样回显，其中包含 `npm run demo -- --profile river-731`：

![read 工具读取 handoff.txt](images/s1-read-handoff.png)

*图 0　一次用户输入触发一次 `read` 工具调用，模型在下一轮把文件内容复述出来*

![同一轮的上下文](images/s2-read-handoff-context.png)

*图 0b　同一轮会话向上滚动，可看到本次会话加载的 Skills、Prompts、Extensions 与工具调用记录*

这一轮交互的关键事实：**一次用户输入 → 1 次工具调用 → 2 次模型调用**，与 `[P4]` 日志的顺序（即将请求模型 → 工具结果已加入上下文 → 即将请求模型）一致。

### A.2 图 1：单轮工具调用的代码级时序图

```mermaid
sequenceDiagram
    autonumber
    participant U as 用户
    participant I as 交互与会话层<br/>interactive-mode.ts
    participant A as Agent 执行层<br/>agent.ts / agent-loop.ts
    participant M as 模型请求层<br/>ai 适配器 → 远端模型
    participant R as read 工具<br/>core/tools/read.ts

    U->>I: 在编辑器输入问题并回车<br/>editor.onSubmit (interactive-mode.ts:3325)
    I->>A: session.prompt(text) (interactive-mode.ts:3494)<br/>→ Agent.prompt() (agent.ts:382)
    A->>A: runLoop() 组装 llmContext (agent-loop.ts:172)
    A->>M: streamAssistantResponse → streamFunction(model, llmContext) (agent-loop.ts:413)
    Note over M: HTTPS/SSE 流式请求与响应
    M-->>A: 返回 toolCall: read(path="handoff.txt")
    A->>R: executeToolCalls (agent-loop.ts:520)
    Note over R: createReadStream 分块读取 (read.ts:301)<br/>按 offset/limit 选行，只保留要显示的内容
    R-->>A: toolResult 文本
    A->>A: currentContext.messages.push(result) (agent-loop.ts:285)
    A->>M: 第二轮 streamFunction（上下文已含工具结果）
    M-->>A: 返回最终文本回复
    A-->>I: emit message_update / message_end (interactive-mode.ts:3649 / :3685)
    I-->>U: 在界面渲染回复
```

### A.3 逐段对照源码

**1）输入入口。** 编辑器提交回调注册在 `interactive-mode.ts:3325` 的 `this.defaultEditor.onSubmit`，它先处理 `/settings`、`/model` 等斜杠命令，普通文本最终走到 `interactive-mode.ts:3494` 的 `await this.session.prompt(text)`。

**2）启动循环。** `session.prompt` 进入 `packages/agent/src/agent.ts:382` 的 `Agent.prompt()`，后者调用 `agent-loop.ts:172` 的 `runLoop()`；`runLoop` 在第 251 行调用 `streamAssistantResponse()`（第 391 行定义）完成“一轮模型调用”。

**3）模型与文件边界。** 模型请求层由 `streamFunction` 承担：它把 `model` 与 `llmContext` 交给 `packages/ai` 中的供应商适配器，再由适配器通过 HTTPS 访问远端模型服务。模型返回 `toolCall: read` 后，`runLoop` 在第 279 行调用 `executeToolCalls()`（第 520 行），由 `coding-agent` 的 `read` 工具真正访问文件系统。

读文件的方式在 `core/tools/read.ts` 中有两条路径：

- `ops.createReadStream`（第 70 行给出本地实现 `readLocalFileChunks`，第 81 行）——**分块流式读取**，只保留需要显示的若干行，适合大文件；
- `ops.readFile`（第 308 行）——**整文件缓冲读取**，用于不支持流式或区间参数特殊（如负数 limit）的情况。

两者由 `isStreamableRange()`（第 122 行）判断：`handoff.txt` 的调用没有传 `offset`/`limit`，属于可流式区间，因此实际走的是**流式读取**。

**4）工具结果回到上下文。** 工具执行完成后，`agent-loop.ts:952–953` 依次发出 `message_start` / `message_end`（`toolResult` 消息），随后在 `runLoop` 的 `for (const result of toolResults)` 循环里执行 `currentContext.messages.push(result)`（第 285 行）——这正是实践 04 中 `[P4] 工具结果已加入上下文` 打印的位置。

**5）第二轮请求。** `runLoop` 再次执行第 251 行的 `streamAssistantResponse`，此时 `llmContext` 中已经包含刚才的工具结果，所以模型能复述出 `handoff.txt` 的内容。

**6）显示回复。** 会话事件在 `interactive-mode.ts:3649` 的 `case "message_update"` 与 `:3685` 的 `case "message_end"` 分支里被处理：前者负责增量渲染（流式输出打字效果），后者负责消息落盘与最终渲染。

### A.4 小结

一次用户输入只产生一次 `Agent.prompt()`，但会产生**两次模型调用**：第一次让模型决定调用哪个工具，第二次把工具结果连同历史一起发给模型生成答案。工具执行本身不消耗 token，但它把“文件内容”塞进了下一次请求的上下文。

## B. 恢复上次会话，继续写 README

### B.1 对照实验

A 阶段结束后退出 Pi，分别用两种方式提问同一句话：

> 接着上次的待办，给 README 起草一条启动说明，写出交接单里的完整启动命令。只用这次会话已有的信息。不要调用工具。如果缺少命令，请直接说明。

**方式一：`-c` 恢复原会话**

```powershell
node .\packages\coding-agent\dist\cli.js -c
```

恢复后能看到 A 阶段的聊天记录；提问后的回答里给出了 `npm run demo -- --profile river-731`，并说明 “river-731 是示例 profile 名”，同时**没有调用任何工具**：

![恢复会话后的回答](images/s3-resume-answer.png)

*图 3　`-c` 恢复会话：回答包含 A 阶段读到的启动命令，且未重新读取文件*

**方式二：`/new` 新建会话**

用 `/new` 开一个空会话，输入完全相同的话，回答变成“无法起草：这条要求缺少必要的输入”，并指出当前会话里没有交接单内容：

![新会话的回答](images/s4-new-session-answer.png)

*图 4　`/new` 新会话：历史为空，模型拿不到启动命令，只能说明信息缺失*

### B.2 图 2：恢复旧会话与新建会话的对照

```mermaid
flowchart TD
    S[A 阶段结束：<br/>Pi 已读到并回答了启动命令] --> Q{如何开始下一次对话}

    Q -->|退出后加 -c 启动| R1[打开 A 阶段保存的会话文件]
    R1 --> R2[从会话文件恢复历史消息<br/>用户提问 + 助手回复 + 工具调用/结果]
    R2 --> R3[用户输入：<br/>给 README 起草启动说明]
    R3 --> R4[请求模型时携带<br/>恢复出的历史 + 本次提问]
    R4 --> R5[回答包含 river-731 命令<br/>未调用工具]

    Q -->|/new| N1[创建新会话<br/>聊天历史为空]
    N1 --> N2[用户输入完全相同的话]
    N2 --> N3[请求模型时只携带本次提问]
    N3 --> N4[回答缺少启动命令<br/>只能说明信息不足]

    classDef ok fill:#e8f5e9,stroke:#43a047
    classDef miss fill:#ffebee,stroke:#e53935
    class R5 ok
    class N4 miss
```

### B.3 源码层面的解释

- **会话持久化**：Pi 把每一次会话写成独立文件（`~/.pi/agent/sessions/<工作目录>/<时间戳>-<uuid>.jsonl`），里面是完整的消息流水，包括用户消息、助手消息、工具调用和工具结果。
- **`-c` / `--continue`**：启动时读取最近一次会话文件，把历史消息重新装载为 `AgentMessage[]`，再交给 `Agent.prompt()` 追加本次输入——因此模型看到的是“历史 + 新问题”。
- **`/new`**：把当前会话换成一个新的空会话文件，`messages` 从空数组开始，模型只能看到新问题本身。

这也解释了两次回答的差异：`-c` 的回答能写出 `river-731`，说明它用的不是这次提问里的信息，而是恢复出来的历史；`/new` 的回答缺少命令，说明新会话没有继承 A 阶段读到的文件内容。

## C. 结论

- 单轮交互的代码路径是：`interactive-mode.ts` 的 `onSubmit` → `Agent.prompt()` → `runLoop()` → `streamAssistantResponse()` → `streamFunction()` → 远端模型；工具调用回来后再走一遍 `streamAssistantResponse()`。
- 工具边界在 `executeToolCalls()`，文件系统访问由 `read` 工具完成；小文件虽走流式读取，但结果仍会整段进入上下文。
- 会话恢复的本质是“把历史消息重新装载进上下文”，而不是重新执行工具；因此 `-c` 能复用 A 阶段已经读到的命令，`/new` 不能。

## 附录：截图清单

| 文件 | 内容 |
|---|---|
| `images/s1-read-handoff.png` | A 阶段：`read handoff.txt` 与完整回显 |
| `images/s2-read-handoff-context.png` | A 阶段：同轮上下文（Skills/Prompts/Extensions） |
| `images/s3-resume-answer.png` | B 阶段：`-c` 恢复后的回答 |
| `images/s4-new-session-answer.png` | B 阶段：`/new` 新会话的回答 |
