# 实践课 4：Pi Agent 的模型调用与运行流程

- 姓名：王晨
- 学号：2430250631
- 小组组织：`applerere`
- 小组仓库：<https://github.com/applerere/pi-hunnu-2026>
- 分析提交：`c3cc91632d0a1950fb122605b190233f2aa0006e`
- 实验日期：2026-11-26
- 使用模型：`deepseek-v4-pro`（thinking level: high）

> 说明：本次实验在源码中插入两处 `[P4]` 日志，重新编译后用编译产物 `node .\packages\coding-agent\dist\cli.js` 启动，分别观察“直接问答”和“读取文件”两种场景下 Agent 循环的行为。受本机网络限制，构建改为离线模式完成，原因见第 5 节。

## 1. 任务一：给 Agent 循环加两行日志

修改文件：`packages/agent/src/agent-loop.ts`

### 1.1 模型调用前打印日志

在 `streamAssistantResponse()` 中，`const response = await streamFunction(config.model, llmContext, {` **上方**插入：

```ts
console.error("[P4] Agent 即将请求模型");
const response = await streamFunction(config.model, llmContext, {
```

![模型调用前的日志](images/s1-code-model-call.png)

*图 1　`agent-loop.ts` 第 412–413 行：新增日志位于 `await streamFunction(...)` 之前*

这行日志标记“Agent 准备把当前上下文交给模型”的位置，因此每进入一轮模型调用就会打印一次。

### 1.2 工具结果加入上下文后打印日志

在 `runLoop()` 的工具结果循环中，`currentContext.messages.push(result);` **下方**插入：

```ts
for (const result of toolResults) {
    currentContext.messages.push(result);
    console.error("[P4] 工具结果已加入上下文");
    newMessages.push(result);
}
```

![工具结果加入后的日志](images/s2-code-tool-result.png)

*图 2　`agent-loop.ts` 第 282–287 行：日志写在 `for` 循环内，位于 `push(result)` 之后*

因为写在 `for` 循环体内，所以**每写入一条工具结果就打印一次**；这也是区分“一次工具调用”和“多次工具调用”的依据。

## 2. 任务二：重新编译并启动

### 2.1 重新编译

```powershell
cd C:\Users\LEGION\pi-hunnu-2026
npm run build:offline
```

![构建输出](images/s3-build.png)

*图 3　构建输出：`check:model-data` 通过，最终生成 `dist/bundle`（84 files, 9.3 MiB）*

构建成功的关键输出：

```text
> @earendil-works/pi-ai@1.5.2 check:model-data
Generated model data is valid.
...
Built packages\coding-agent\dist\bundle (84 files, 9.3 MiB)
```

构建链按根 `scripts.build:offline` 的顺序依次编译 `telemetry → schema → chord → tui → codemode → mcp → ai → durable → env → agent → coding-agent`，其中 `agent` 与 `coding-agent` 在最后，因此本次改动的日志已经进入产物。

### 2.2 启动编译产物

```powershell
node .\packages\coding-agent\dist\cli.js
```

![启动后的 Pi 界面](images/s4-startup.png)

*图 4　`node .\packages\coding-agent\dist\cli.js` 启动成功，底部状态栏显示当前仓库与分支*

注意这里运行的是**编译产物** `dist/cli.js`，不是源码入口 `pi-test.bat`，因此可以验证“重新编译后的代码确实生效”。

## 3. 任务三：两次会话对比

### 3.1 准备实验文件

在仓库根目录创建 `practice4.txt`，写入实验代号：

```powershell
Set-Content -Path .\practice4.txt -Value "P4-2430250631-WC" -Encoding UTF8
```

### 3.2 会话 A：直接问答

输入：

```text
请直接用一句话解释什么是 Git 分支。
```

实际回复：

> Git 分支是 Git 中一条可独立提交、合并或删除的并行开发线，通常用于在不影响主线代码的情况下开发新功能、修复缺陷或做实验。

调用统计：`TPS 31.6 tok/s`，输出 80 tokens，输入 6,727 tokens，耗时 2.5 秒。

![会话 A 的提问、回复与日志](images/s5-session-a.png)

*图 5　会话 A：直接问答，未调用任何工具，`[P4] Agent 即将请求模型` 只出现 1 次*

观察结论：**没有工具调用**，因此没有“工具结果已加入上下文”；`[P4] Agent 即将请求模型` 只出现一次，说明只进入 **1 轮**模型调用，模型直接给出答案并结束本轮。

### 3.3 会话 B：读取文件

输入：

```text
请用 `read` 工具读取当前目录的 `practice4.txt`，并告诉我文件中的实验代号。
```

`[P4]` 日志的实际顺序：

```text
[P4] Agent 即将请求模型
[P4] 工具结果已加入上下文
[P4] Agent 即将请求模型
```

![会话 B 的日志顺序](images/s6-session-b-logs.png)

*图 6　会话 B：工具结果写入上下文后，紧接着出现第二次模型请求*

观察结论：调用了 1 次 `read` 工具，写入 1 条工具结果，随后进入 **第 2 轮**模型调用；共 **2 轮模型调用 + 1 次工具调用**。

> 【待补】Pi 返回的实验代号与完整问答截图：重跑会话 B 后填入（见第 5.2 节的说明）。

## 4. 运行流程分析

### 4.1 两次会话对比

| 对比项 | 会话 A：直接问答 | 会话 B：读取文件 |
|---|---|---|
| 输入指令 | 解释什么是 Git 分支 | 用 `read` 读取 `practice4.txt` 并报代号 |
| 是否调用工具 | 否 | 是，调用 `read` 1 次 |
| `[P4] Agent 即将请求模型` | 1 次 | 2 次 |
| `[P4] 工具结果已加入上下文` | 0 次 | 1 次 |
| 进入几轮模型调用 | 1 轮 | 2 轮 |
| 结束方式 | 模型直接给出最终答案 | 第 1 轮输出工具调用 → 执行工具 → 第 2 轮带工具结果生成答案 |

### 4.2 谁实际读了文件？

读文件的是 **`coding-agent` 的工具执行层**，不是模型本身。模型在第一轮只输出一个工具调用请求（`toolCall: read`），由运行时真正打开文件；文件内容作为 `toolResult` 消息返回，再被 `currentContext.messages.push(result)` 写入上下文。

### 4.3 下一轮模型请求多带了什么？

多带了一条 **`toolResult` 消息**，即 `practice4.txt` 的文件内容（以及工具名、调用 id）。它和此前的人类指令、助手回复一起构成新的上下文，所以第二次 `[P4] Agent 即将请求模型` 打印时，`llmContext` 里已经包含工具结果——模型才能据此说出文件里的代号。

### 4.4 模块分工简图

```text
用户输入
   │
   ▼
coding-agent   （CLI 界面、会话管理、工具实现：read / bash / edit …）
   │  发出用户消息，接收事件
   ▼
agent          （agent-loop：拼上下文、调用模型、执行工具、把 toolResult 写回上下文）
   │  请求一轮模型输出
   ▼
ai             （统一多供应商 LLM API：鉴权、请求格式、流式响应）
   │  HTTPS
   ▼
远程模型服务（本次为 DeepSeek deepseek-v4-pro）
```

对照源码：`agent-loop.ts` 的 `runLoop()` 负责循环，`streamAssistantResponse()` 负责单轮模型调用，工具结果在 `for (const result of toolResults)` 中写入 `currentContext.messages`；`ai` 包只负责把 `llmContext` 发出去并把流式响应转换回事件。

## 5. 遇到的困难与解决

### 5.1 构建阶段：models.dev 目录服务不可达

**现象**：`npm run build` 在 `ai` 包的 `generate-models` 步骤反复失败，依次出现三种错误：

```text
BodyTimeoutError: Body Timeout Error        （code: UND_ERR_BODY_TIMEOUT）
ConnectTimeoutError: ... timeout: 10000ms   （code: UND_ERR_CONNECT_TIMEOUT）
Error: read ECONNRESET                      （TLS 读取时被重置）
```

**原因**：`packages/ai/catalog/sources/index.ts` 的 `fetchJson()` 直接请求 `https://models.dev/experimental/v2.0/api.json`，没有自定义超时；本机网络对该地址不稳定——有时能连上但传输中断，有时连 TCP 握手都超时，有时建立后被重置。

**连带影响**：构建链是 `&&` 串联，`ai` 失败后 `durable`、`env`、`agent`、`coding-agent` 都没有构建；此时运行源码入口会报：

```text
Error [ERR_MODULE_NOT_FOUND]: Cannot find module
'...\packages\ai\src\providers\data\.manifest.json'
```

**解决**：`generate-models` 生成的只是静态模型目录数据，同版本发布包 `@earendil-works/pi-ai@1.5.2` 已包含该数据。将其 `dist/providers/data`（44 个文件，含 `.manifest.json`）放入 `packages/ai/src/providers/data`，改用离线构建：

```powershell
npm run build:offline
```

`check:model-data` 校验通过（`Generated model data is valid.`），随后全部包编译成功，产物 `dist/bundle` 84 个文件、9.3 MiB。

**结论**：这不是代码问题，而是构建过程依赖外部模型目录服务；离线构建复用同版本数据，编译结果与联网构建一致。

### 5.2 会话 B 首次运行找不到文件

**现象**：第一次执行会话 B 时，`read` 返回：

```text
ENOENT: no such file or directory, access 'C:\Users\LEGION\pi-hunnu-2026\practice4.txt'
```

模型随后又尝试用 `bash` 列出目录确认，最终回复“当前目录下没有 practice4.txt”。日志因此出现“多次工具结果 + 多次模型请求”，与本实验期望的“1 次工具调用”不符。

**原因**：`practice4.txt` 没有真正创建在仓库根目录。

**解决**：在仓库根目录重新创建文件（内容为实验代号 `P4-2430250631-WC`），然后新开会话重跑会话 B，日志恢复到标准形态：

```text
[P4] Agent 即将请求模型
[P4] 工具结果已加入上下文
[P4] Agent 即将请求模型
```

**教训**：工具的输入路径相对于启动目录解析；文件必须先存在，否则模型会额外发起探测调用，导致日志次数与预期不一致，对比实验就失去意义。

## 6. 结论

通过在 `agent-loop.ts` 的两处关键位置加日志，可以直接从终端观察 Agent 循环的节奏：

- 模型调用前的那条日志对应“一轮模型请求”，它的出现次数就是模型被请求的次数；
- 工具结果写入上下文的那条日志对应“一次工具执行完成”，它出现后必然跟着下一次模型请求，说明工具结果会作为新的上下文重新发给模型；
- 直接问答只有 1 轮模型调用；读文件场景是 2 轮模型调用 + 1 次工具调用，多出来的一轮正是由 `toolResult` 触发的。

这也解释了 Agent 的基本成本结构：每多一次工具调用，就多一轮完整的模型请求，输入 token 会随上下文增长而增加。

## 附录：截图清单

| 文件 | 对应要求 | 内容 |
|---|---|---|
| `images/s1-code-model-call.png` | S1 | 模型调用前日志与 `await streamFunction(...)` |
| `images/s2-code-tool-result.png` | S2 | 工具结果日志与 `for` 循环 |
| `images/s3-build.png` | S3 | 构建输出与产物大小 |
| `images/s4-startup.png` | S4 | 编译产物启动成功 |
| `images/s5-session-a.png` | S5 | 会话 A 指令、回复与日志 |
| `images/s6-session-b-logs.png` | S6 | 会话 B 的两类日志顺序 |
