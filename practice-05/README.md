# 实践课5：Pi Agent 工具调用与会话恢复（源码泛读与功能定位）

本报告从一次真实的 Pi 操作回到源码：先用 `read` 工具读取交接单（阶段 A），再对比"恢复旧会话（`-c`）"与"新建会话（`/new`）"两种情况（阶段 B），最后把过程对应到具体源码位置，给出两张图。

## 基本信息

| 项目 | 内容 |
|---|---|
| 姓名 / 拼音 | 占竞 / zhanjing |
| 学号 | 202430224058 |
| GitHub 登录名 | Jing-Zhan |
| 个人作业仓库 | <https://github.com/Jing-Zhan/pi-agent-practice-1> |
| 小组组织仓库 | <https://github.com/Learning-Rate-LR/pi-hunnu-2026> |
| 实验目录 | `D:\大三上作业\系统设计与分析\pi-hunnu-2026` |
| 启动方式 | `node .\packages\coding-agent\dist\cli.js`（源码构建产物，0.86.1） |
| 模型 | `deepseek/deepseek-v4-pro` |
| 本组随机标识 | `river-843` |

## 1. 阶段 A：单轮交互与工具调用

在工作目录创建 `handoff.txt`（文件同时保存在 `images/handoff.txt`）：

```text
待办：补充 README 的启动说明
启动命令：npm run demo -- --profile river-843
```

启动本地构建的 Pi，在新会话输入：

```text
请用 read 工具读取当前目录的 handoff.txt，原样告诉我待办和启动命令。
```

![单轮工具调用](images/p5-01-read-handoff.png)

*图 1 阶段 A：输入指令后 Pi 先请求模型，模型要求调用工具，界面出现两条 `read D:/大三上作业/系统设计与分析/pi-hunnu-2026/handoff.txt:1` 的工具记录，随后原样答出"待办：补充 README 的启动说明 / 启动命令：npm run demo -- --profile river-843"。*

这一轮是"一次用户输入、两次模型调用"：第一次模型决定调用 `read`，工具执行后把结果回填，第二次模型才给出最终回复。

### 图 1：单轮工具调用的代码级时序图

```mermaid
sequenceDiagram
  autonumber
  participant U as 用户
  participant I as 交互与会话层<br/>modes/interactive/interactive-mode.ts
  participant A as Agent 执行层<br/>agent/agent.ts + agent-loop.ts
  participant M as 模型请求层<br/>ai（streamFunction / provider adapter）
  participant R as read 工具<br/>coding-agent/core/tools/read.ts

  U->>I: 在输入框敲入"请用 read 工具读取 handoff.txt…"并回车
  I->>I: defaultEditor.onSubmit(text)（第 3077 行）
  I->>A: this.session.prompt(text)（第 3246 行）
  A->>A: Agent.prompt()（agent.ts 第 366 行）→ runPromptMessages()（第 425 行）→ runAgentLoop()（第 430 行）
  A->>M: runLoop（agent-loop.ts 第 162 行）→ streamAssistantResponse（第 340 行）→ streamFunction(model, llmContext)（第 363 行）
  M->>M: provider adapter 把 messages 序列化为 HTTP 请求（DeepSeek / openai-completions）
  M-->>A: 流式响应：一段文本 + tool_call(read, handoff.txt)
  A->>R: executeToolCalls(currentContext, message, config, signal, emit)（第 239 行）
  R->>R: fs.promises.readFile(absolutePath) 读成 Buffer → buffer.toString("utf-8")（第 134–135 行，缓冲区读取）
  R-->>A: 工具结果消息（文件全文）
  A->>A: currentContext.messages.push(result)（第 244 行）
  A->>M: 下一轮 streamAssistantResponse（上下文里多了一条 tool 结果）
  M-->>A: 最终文本回复
  A-->>I: 事件 message_start / message_update / message_end（第 3341 / 3365 / 3400 行）
  I-->>U: 渲染到终端，用户看到最终答案
```

图注（与源码逐一对应）：

- **输入入口**：`interactive-mode.ts` 里编辑器回调 `this.defaultEditor.onSubmit = async (text) => {...}`，命令处理完之后调用 `this.session.prompt(text)`。
- **启动循环**：`agent.ts` 的 `Agent.prompt()` → `runPromptMessages()` → `runAgentLoop()`（`agent-loop.ts`）。
- **模型与文件边界**：请求模型是 `streamAssistantResponse` 里的 `streamFunction(config.model, llmContext, ...)`；再往下是 `packages/ai` 的 provider adapter 与远端服务之间的 HTTP 流。文件系统调用只发生在 `read` 工具里：`packages/coding-agent/src/core/tools/read.ts` 使用 `fs.promises.readFile` 一次性读成 `Buffer`，再 `buffer.toString("utf-8")` 转文本——**是缓冲区（整体）读取，不是流式读取**（源码里没有 `createReadStream`）。
- **显示回复**：回到 `interactive-mode.ts`，会话事件按类型分发，`case "message_start"`（3341）、`case "message_update"`（3365，流式增量更新）、`case "message_end"`（3400，收尾）负责把回复画到终端。

## 2. 阶段 B：恢复上次会话，继续写 README

退出 Pi 后，在同一个项目目录用原来的启动命令加上 `-c`（`--continue`）重新打开：

```powershell
node .\packages\coding-agent\dist\cli.js -c
```

![恢复旧会话](images/p5-02-continue-restored.png)

*图 2 加 `-c` 重启后，终端里直接显示出阶段 A 的历史：`handoff.txt` 的待办与启动命令都在卷屏里，说明历史消息已从会话文件恢复。*

输入与新建会话时完全相同的问题：

```text
接着上次的待办，给 README 起草一条启动说明，写出交接单里的完整启动命令。只用这次会话已有的信息。不要调用工具。如果缺少命令，请直接说明。
```

![恢复会话的回答](images/p5-03-continue-answer.png)

*图 3 恢复旧会话后：Pi 直接给出 README 启动说明草稿，包含完整命令 `npm run demo -- --profile river-843`；画面上没有任何工具调用记录（提示词也要求"不要调用工具"），说明它用的是**恢复出来的历史消息**，没有重新读文件。*

然后输入 `/new` 新建会话：

![新建会话](images/p5-04-new-session.png)

*图 4 `/new` 之后是空历史的新会话（同一目录、同一模型）。*

在**新会话**里输入完全相同的提示词，结果不同：

![新会话的回答](images/p5-05-new-answer.png)

*图 5 同一句话在新会话里：Pi 明确说明"本次会话上下文中没有'上次的待办'或'交接单'的任何内容"，无法给出命令，并请我提供命令原文或文件路径，同时表示"不会臆造命令写进 README"。*

### 两次对比

| 项目 | 恢复旧会话（`-c`） | 新建会话（`/new`） |
|---|---|---|
| 上下文来源 | 阶段 A 保存的会话文件（`~/.pi/agent/sessions/<编码后的工作目录>/*.jsonl`） | 空的聊天历史 |
| 是否重新读文件 | 否 | 否 |
| 是否答出完整命令 | 是：`npm run demo -- --profile river-843` | 否：说明缺少信息，要求提供 |
| 结论 | 使用了恢复出来的历史消息 | 历史为空，模型无从得知交接单内容 |

### 图 2：恢复旧会话与新建会话的对照图

```mermaid
graph TD
  S["A 阶段结束：Pi 已读到并回答了启动命令"] --> X["退出 Pi"]
  S --> Y["在当前会话输入 /new"]

  X --> C1["重新启动：node .\\packages\\coding-agent\\dist\\cli.js -c"]
  C1 --> C2["Pi 打开 A 阶段保存的会话文件<br/>~/.pi/agent/sessions/&lt;cwd 编码&gt;/*.jsonl"]
  C2 --> C3["从会话文件恢复历史消息到上下文<br/>（含 handoff.txt 的待办与启动命令）"]
  C3 --> C4["用户提问：起草 README 的启动说明"]
  C4 --> C5["请求模型：恢复出的历史消息 + 本次提问"]
  C5 --> C6["答出完整启动命令<br/>npm run demo -- --profile river-843"]

  Y --> N1["Pi 创建一个聊天历史为空的新会话"]
  N1 --> N2["用户提问：完全相同的提问"]
  N2 --> N3["请求模型：只有本次提问<br/>（历史里没有 A 阶段的内容）"]
  N3 --> N4["说明缺少信息，要求提供命令或文件路径"]
```

## 3. 对应到源码

| 观察到的行为 | 源码位置 | 说明 |
|---|---|---|
| `-c` 能接着上次会话 | `packages/coding-agent/src/cli/args.ts`（`--continue/-c` 解析）+ `src/main.ts`（按参数选择会话） | 启动时根据参数决定是新建会话还是恢复已有会话 |
| 历史消息持久化在磁盘 | `packages/coding-agent/src/core/session-manager.ts`（`getDefaultSessionDir`、`sessions/<encoded-cwd>`） | 每轮消息写入 `~/.pi/agent/sessions/<cwd 编码>/*.jsonl`，本次实验该目录下有 22 个会话文件 |
| `/new` 清空历史 | `interactive-mode.ts` 的斜杠命令处理分支 | 新建会话，后续请求不再携带旧消息 |
| 工具结果进入上下文 | `packages/agent/src/agent-loop.ts` 第 244 行 `currentContext.messages.push(result)` | 与图 1 第 11 步对应 |
| 文本回复如何显示 | `interactive-mode.ts` 的 `message_update` / `message_end` 分支 | 流式增量渲染后收尾 |

关于 `read` 工具的读取方式，源码核对结论是**缓冲区读取**：

```ts
// packages/coding-agent/src/core/tools/read.ts
import { access as fsAccess, readFile as fsReadFile } from "fs/promises";
...
const buffer = await ops.readFile(absolutePath);   // 一次性读入 Buffer
const textContent = buffer.toString("utf-8");      // 再整体解码为文本
```

也就是说，工具层拿到的永远是"完整文件内容"这一条结果消息，模型在下一轮请求里看到的是全文（受上下文窗口限制时才会被截断/压缩），不存在"边读边喂给模型"的流式读取路径。

## 4. 结论

1. **谁读了文件**：`read` 工具（进程内的文件系统调用），模型只提出调用请求。
2. **恢复会话的本质**：`-c` 把磁盘上的会话文件读回来，作为本次请求的历史消息一起发给模型；所以同一个问题在两种会话里得到的答案不同，差别不在模型，而在上下文。
3. **新建会话的风险**：历史为空时模型不会"猜"命令，而是明确说明缺少信息——这正好说明上下文恢复对连续任务是有实际作用的。

## 5. 自查

| 要求 | 对应内容 | 完成 |
|---|---|---|
| `handoff.txt` 两行内容、随机标识 | 第 1 节 | 是 |
| 阶段 A：read 工具读取的实际记录 | 图 1 | 是 |
| 图 1：单轮工具调用时序图（含真实函数/语句） | 第 1 节 Mermaid sequenceDiagram | 是 |
| 阶段 B：`-c` 恢复 vs `/new` 新建，两次回答 | 图 2–图 5 + 对比表 | 是 |
| 图 2：两条分支的对照流程图 | 第 2 节 Mermaid graph | 是 |
| 对应到源码 | 第 3 节表格与 `read.ts` 片段 | 是 |
