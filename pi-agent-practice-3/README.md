# 实践课 3：Pi Agent 源码获取、依赖安装与本地编译

- 姓名：王晨
- 学号：202430224083
- 专业班级：软件工程 2024 级 软件工程 2 班
- 小组组织：`applerere`
- 小组仓库：<https://github.com/applerere/pi-hunnu-2026>
- 分析提交：`c3cc91632d0a1950fb122605b190233f2aa0006e`
- 实验日期：2026-11-23

> 说明：本文所有结论都来自本机实际操作与截图，命令输出中的版本号、包数量、文件大小均为本人环境实测值。

## 1. 任务一：开发工具检查

在 PowerShell 中逐条检查三个工具：

```powershell
node --version
npm --version
git --version
```

实测结果：

| 工具 | 版本 | 说明 |
|---|---|---|
| Node.js | `v22.23.4` | 满足根项目 `>=22.19.0`，但低于部分子依赖要求（见 4.2） |
| npm | `10.9.9` | 随 Node.js 安装，未单独升级 |
| Git | `2.56.0.windows.4` | 用于克隆与版本核对 |

![开发工具版本](images/s1-env-versions.png)

*图 1　node / npm / git 三个工具的版本*

Node.js 版本的依据不是猜测，而是根目录 `package.json` 中的 `engines` 字段（`>=22.19.0`）。作业建议使用 Node.js 24 LTS，本机当时仍是 22.23.4，这一点在安装依赖时以 `EBADENGINE` 警告的形式暴露出来，处理过程见第 7 节。

## 2. 任务二：源码获取与版本确认

```powershell
Get-Location
git remote -v
git branch --show-current
git rev-parse HEAD
git status --short
```

实测结果：

```text
本地路径：C:\Users\LEGION\pi-hunnu-2026
origin：https://github.com/hunnuOpenSourceSoftware2026/pi-hunnu-2026.git
分支：main
HEAD：c3cc91632d0a1950fb122605b190233f2aa0006e
工作区状态：clean（git status --short 无输出）
```

![仓库路径、远端、分支与提交号](images/s2-repo-git-info.png)

*图 2　本地仓库的路径、origin、分支与完整提交号*

从截图可以得到三个结论：源码确实已经落到本地磁盘（不是只打开了网页）；当前分支是 `main`；提交号与小组仓库分析时使用的提交一致，说明后续构建针对的是同一个版本。

需要说明的是：截图采集时 `origin` 仍指向**教师课程仓库**；小组 fork 位于 `applerere/pi-hunnu-2026`，两者提交一致。后续小组协作开发前应执行：

```powershell
git remote set-url origin https://github.com/applerere/pi-hunnu-2026.git
```

## 3. 任务三：阅读构建配置

### 3.1 根目录的构建脚本

用 VS Code 打开仓库根目录，定位 `package.json` 的 `scripts.build`（第 15 行）：

```json
"build": "cd packages/telemetry && npm run build && cd ../schema && npm run build && cd ../chord && npm run build && cd ../tui && npm run build && cd ../codemode && npm run build && cd ../mcp && npm run build && cd ../ai && npm run build && cd ../durable && npm run build && cd ../env && npm run build && cd ../agent && npm run build && cd ../coding-agent && npm run build"
```

![package.json 中的 build 脚本](images/s3-build-script.png)

*图 3　根 `package.json` 的 `scripts.build`（第 15 行）*

这条脚本用 `&&` 把 11 个子包串起来，顺序是：

```text
telemetry → schema → chord → tui → codemode → mcp → ai → durable → env → agent → coding-agent
```

`&&` 的含义是“前一条命令成功才继续”，所以任何一个子包构建失败，整条链就会中断——这也是后面排查问题的关键线索。

### 3.2 Node.js 版本要求

同一文件的 `engines` 字段（第 69 行）：

```json
"engines": {
  "node": ">=22.19.0"
}
```

![package.json 中的 engines 字段](images/s3-engines.png)

*图 4　根 `package.json` 的 `engines.node`（第 69 行）*

**回答报告要求的问题：**

- Node.js 版本要求写在哪里？——根 `package.json` 的 `engines.node`，本次为 `>=22.19.0`。
- `npm run build` 实际从哪里读取命令？——从根 `package.json` 的 `scripts.build`。npm 本身不包含 TypeScript 编译逻辑，它只是按脚本里的字符串顺序执行命令；真正的编译由各子包自己的 `build` 脚本（多为 `tsc -p tsconfig.build.json`）完成。

## 4. 任务四：安装项目依赖

### 4.1 执行安装

确认当前目录包含根 `package.json` 后执行：

```powershell
npm install --ignore-scripts
```

![npm install 输出](images/s4-npm-install.png)

*图 5　`npm install --ignore-scripts` 的输出：335 个包、358 个审计、0 漏洞*

输出要点：

```text
added 335 packages, and audited 358 packages in 2m
57 packages are looking for funding
found 0 vulnerabilities
```

### 4.2 命令与警告分析

**命令的作用**：根据 `package.json` 与 `package-lock.json` 解析并下载依赖，在根目录建立 `node_modules`，同时把 workspace 内的本地包互相链接；`--ignore-scripts` 跳过 `postinstall`、`prepare` 等生命周期脚本，避免安装阶段执行未经检查的脚本，但不影响之后手动执行 `npm run build`。这里没有 `-g`，装的是项目依赖，不会生成全局 `pi` 命令。

**警告逐条解读**：

| 输出 | 含义 | 是否影响构建 |
|---|---|---|
| `EBADENGINE @p3/app required >=24.4.0, current v22.23.4` | 某个子包要求更高的 Node 版本 | 不阻断安装与本次构建，但属于环境不匹配 |
| `deprecated node-domexception@1.0.0` | 该包已弃用，建议改用平台原生实现 | 否 |
| `deprecated prebuild-install@7.1.3` | 原生模块预编译工具不再维护 | 否 |
| `found 0 vulnerabilities` | 本次依赖审计未发现已知漏洞 | 否，且**不等于构建成功** |
| `npm notice New major version ... 12.2.3` | 有新版 npm | 否，未按提示全局升级 |

这里要特别说明：`found 0 vulnerabilities` 只是依赖审计结论，`added 335 packages` 也只说明包已落盘，都不能证明源码已经编译成功——真正的证据在第 5 节。

## 5. 任务五：本地编译与产物验证

### 5.1 执行构建

```powershell
npm run build
```

构建按 3.1 的顺序逐个包执行，前 6 个包（telemetry、schema、chord、tui、codemode、mcp）都是 `tsc -p tsconfig.build.json`，速度很快；`ai` 包会先执行 `generate-models` 联网拉取模型目录数据；最后由 `coding-agent` 完成 TypeScript 编译、资源复制与 esbuild 打包。

构建结束时的关键输出：

```text
Built packages\coding-agent\dist\bundle (84 files, 9.4 MiB)
```

### 5.2 验证产物

```powershell
$LASTEXITCODE
Test-Path .\packages\coding-agent\dist\bundle\cli.js
node .\packages\coding-agent\dist\bundle\cli.js --version
```

![构建结束、退出码、产物存在与版本号](images/s5-build-verify.png)

*图 6　构建结束输出、退出码 0、产物存在（True）与版本号 1.5.2*

三项结果：

| 检查 | 结果 |
|---|---|
| `$LASTEXITCODE` | `0` |
| `Test-Path .\packages\coding-agent\dist\bundle\cli.js` | `True` |
| `node .\packages\coding-agent\dist\bundle\cli.js --version` | `1.5.2` |

这三项必须同时成立才算构建成功：退出码证明整条 `&&` 链没有中断，`Test-Path` 证明产物真的生成在磁盘上，`--version` 证明产物可以执行且版本与源码包一致（`@earendil-works/pi-coding-agent@1.5.2`）。

## 6. 任务六：启动本地源码版本并完成一次会话

### 6.1 验证源码入口

```powershell
.\pi-test.bat --version
```

![pi-test.bat 的版本输出](images/s6-pi-test-version.png)

*图 7　`.\pi-test.bat --version` 输出 1.5.2*

`pi-test.bat` 名字里带 test，但并不是跑测试集：它调用 `pi-test.ps1`，由 Node.js 加载源码解析器后直接运行 `packages/coding-agent/src/cli.ts`。因此它验证的是**源码**，而不是 `dist` 里的编译产物，也不是第一次实践课安装的全局 `pi`。

### 6.2 启动交互界面

```powershell
.\pi-test.bat
```

启动后可以看到当前仓库的 `AGENTS.md` 内容、可用的 Skills、Prompts 与 Extensions，底部状态栏显示当前目录与分支：

```text
D:\code\pi-hunnu-2026 (main)
```

同时界面提示有新版本 1.6.0 可用——这恰好是“运行的是本地源码”的旁证：本地源码版本是 1.5.2，而更新提示来自远端版本信息。

![本地源码启动界面](images/s7-pi-ui.png)

*图 8　`.\pi-test.bat` 启动后的界面：加载本地 AGENTS.md、Skills、Prompts、Extensions*

### 6.3 完成一次对话

按作业要求发送一个不涉及文件修改的问题：

```text
请用一句话说明源码和编译产物的区别。只回答问题，不修改文件。
```

实际回复：

> 源码是人类可读、可编辑的程序文本，而编译产物是编译器把源码转换成的、机器可直接执行的二进制或中间代码。

本次调用统计：模型 `deepseek-v4-pro`，输出 73 tokens，输入 6,704 tokens，耗时 11.2 秒。

![对话与模型回复](images/s8-pi-chat.png)

*图 9　本地源码版完成一次问答：提示词、模型回复与调用统计*

退出后还可以用编译产物做对比：

```powershell
node .\packages\coding-agent\dist\bundle\cli.js
```

**回答报告要求的问题：**

- **如何确保运行的是本地源码？** 一是入口不同：用 `.\pi-test.bat` 而不是全局命令 `pi`，前者直接指向 `packages/coding-agent/src/cli.ts`；二是版本核验：`pi-test.bat --version` 与本地包版本 1.5.2 一致，而界面又提示远端已有 1.6.0；三是界面状态栏显示当前仓库路径与分支。
- **源码入口与 `dist/bundle/cli.js` 各适合什么场景？** 源码入口适合开发调试：改完 `src` 下的代码即可运行，无需构建，但启动时要经过 TypeScript 源码解析，速度较慢；`dist/bundle/cli.js` 是构建产物，接近发布形态，启动快、可分发，适合验证“构建出来的东西能不能用”，但修改源码后必须重新 `npm run build` 才会生效。

## 7. 遇到的困难与解决过程

### 7.1 构建卡在 `Fetching models.dev catalog...`

**现象**：执行 `npm run build` 后，前 6 个包很快通过，到 `ai` 包时输出停在：

```text
> @earendil-works/pi-ai@1.5.2 generate-models
> node catalog/generate.ts --strict
Fetching models.dev catalog...
```

十几分钟没有新输出。

**原因定位**：查看 `packages/ai/catalog/sources/models-dev.ts` 可知，`generate-models` 会请求 `https://models.dev/experimental/v2.0/api.json` 获取模型目录；该域名在本机网络下可以解析但连接极慢，而脚本中的 `fetch` 没有设置超时，因此表现为“长时间无输出”。这不是编译器卡死，而是网络等待。

**错误处理**：一开始我按 Ctrl+C 中断了构建，接着直接运行 `.\pi-test.bat`，得到：

```text
Error [ERR_MODULE_NOT_FOUND]: Cannot find module
'...\packages\ai\src\providers\data\.manifest.json'
```

**原因分析**：`.manifest.json` 是 `generate-models` 的产物，构建被中断时它还没生成，而源码解析器恰好依赖这个文件，所以源码入口起不来。这说明 `npm run build` 的 `&&` 链一旦中断，后续 `durable`、`agent`、`coding-agent` 也都没有构建，仓库处于“半成品”状态。

**解决**：重新完整执行 `npm run build`，这次让 `generate-models` 一直跑到结束，等网络返回后再继续后续包；构建完成后 `.manifest.json` 与 `dist/bundle/cli.js` 都存在，`pi-test.bat` 恢复正常。

**经验**：`Fetching ...` 这类联网步骤没有超时，判断“卡死”前应先确认是网络慢还是程序挂起；中途 Ctrl+C 会留下不一致的中间状态，必须整条链重跑。

### 7.2 `EBADENGINE`：Node 版本偏低

**现象**：`npm install` 输出

```text
npm warn EBADENGINE package: '@p3/app@0.0.1',
npm warn EBADENGINE required: { node: '>=24.4.0' },
npm warn EBADENGINE current: { node: 'v22.23.4', npm: '10.9.9' }
```

**分析**：根项目只要求 `>=22.19.0`，但某个子依赖要求 `>=24.4.0`。这是警告而非错误，本次安装与构建都能完成，但说明环境没有完全对齐。

**处理**：记录该警告并继续实验；后续若要长期开发，建议升级到 Node.js 24 LTS 后重新 `npm install`，使依赖树与声明一致。

### 7.3 两个仓库路径的说明

版本核对截图是在 `C:\Users\LEGION\pi-hunnu-2026` 完成的；构建与运行验证在 `D:\code\pi-hunnu-2026` 完成（同一提交 `c3cc916…`）。作业要求尽量使用全英文路径，`D:\code\pi-hunnu-2026` 满足该要求，后续开发建议统一使用这一个目录。

## 8. 结论

本次实验完整走通了“源码在哪里、依赖装在哪里、构建执行了什么、正在运行哪个版本”这条链路：

- 源码：本地仓库 `main` 分支，提交 `c3cc91632d0a1950fb122605b190233f2aa0006e`；
- 依赖：根目录 `node_modules`，由 `npm install --ignore-scripts` 安装 335 个包；
- 构建：根 `scripts.build` 串行执行 11 个子包，最终产出 `dist/bundle`（84 个文件、9.4 MiB）；
- 运行：`.\pi-test.bat` 运行本地 TypeScript 源码，版本 1.5.2，并成功完成一次模型问答；`node .\packages\coding-agent\dist\bundle\cli.js --version` 验证编译产物可用。

过程中最有价值的两点体会：一是“安装成功”不等于“构建成功”，必须有退出码、产物路径与可执行版本三重证据；二是联网步骤没有超时机制时容易误判为卡死，中断构建会留下缺文件的不一致状态，正确的做法是先判断网络再决定是否重跑。

## 附录：截图清单

| 文件 | 对应任务 | 内容 |
|---|---|---|
| `images/s1-env-versions.png` | 任务一 | node / npm / git 版本 |
| `images/s2-repo-git-info.png` | 任务二 | 路径、origin、分支、提交号 |
| `images/s3-build-script.png` | 任务三 | `scripts.build` 定义 |
| `images/s3-engines.png` | 任务三 | `engines.node` 定义 |
| `images/s4-npm-install.png` | 任务四 | 安装输出与审计结果 |
| `images/s5-build-verify.png` | 任务五 | 构建结束、退出码、产物与版本 |
| `images/s6-pi-test-version.png` | 任务六 | `pi-test.bat --version` |
| `images/s7-pi-ui.png` | 任务六 | 本地源码启动界面 |
| `images/s8-pi-chat.png` | 任务六 | 提问与模型回复 |
