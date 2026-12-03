# 实践课4：Pi Agent 的模型调用与运行流程

本报告在实践课 3 已构建成功的 Pi 仓库上，给 Agent 循环加两行日志并重新编译，再通过"直接问答"与"读取文件"两次会话，观察 Pi 什么时候请求模型、工具结果如何进入下一轮对话。

## 基本信息

| 项目 | 内容 |
|---|---|
| 姓名 / 拼音 | 占竞 / zhanjing |
| 学号 | 202430224058 |
| GitHub 登录名 | Jing-Zhan |
| 个人作业仓库 | <https://github.com/Jing-Zhan/pi-agent-practice-1> |
| 小组组织仓库 | <https://github.com/Learning-Rate-LR/pi-hunnu-2026> |
| 实验目录 | `D:\大三上作业\系统设计与分析\pi-hunnu-2026`（提交 `1e0fe20497ede31346957636d1ee38a2e61f69d0`） |
| 实验模型 | `deepseek-v4-pro`（两次会话使用同一模型，即当前默认模型） |

## 1. 任务一 给 Agent 循环加两行日志

修改文件：`packages/agent/src/agent-loop.ts`。本小组版本的行号与教师演示版本不同，按语句搜索定位。

### 1.1 在模型调用前打印日志

`streamAssistantResponse` 里，`const response = await streamFunction(...)` **上方**插入一行（本版本在第 362 行）：

```ts
console.error("[P4] Agent 即将请求模型"); // 新增
const response = await streamFunction(config.model, llmContext, {
```

![模型请求日志](images/p4-01-stream-log.png)

*图 1（S1）`packages/agent/src/agent-loop.ts` 第 362 行的 `console.error("[P4] Agent 即将请求模型"); // 新增`，紧接其下就是 `const response = await streamFunction(config.model, llmContext, {`；面包屑显示所在函数 `streamAssistantResponse`，标签页标题带 `M` 表示已修改。*

### 1.2 在工具结果加入上下文后打印日志

`runLoop` 的 `for (const result of toolResults)` 循环里，`currentContext.messages.push(result);` **下方**插入一行（本版本在第 245 行）：

```ts
for (const result of toolResults) {
    currentContext.messages.push(result);
    console.error("[P4] 工具结果已加入上下文"); // 新增
    newMessages.push(result);
}
```

![工具结果日志](images/p4-02-tool-log.png)

*图 2（S2）第 243–246 行的 `for` 循环、`currentContext.messages.push(result);` 与紧随其后的 `console.error("[P4] 工具结果已加入上下文"); // 新增`。*

### 1.3 代码差异

```diff
diff --git a/packages/agent/src/agent-loop.ts b/packages/agent/src/agent-loop.ts
--- a/packages/agent/src/agent-loop.ts
+++ b/packages/agent/src/agent-loop.ts
@@ for (const result of toolResults) {
     currentContext.messages.push(result);
+    console.error("[P4] 工具结果已加入上下文"); // 新增
     newMessages.push(result);
 }
@@ streamAssistantResponse
+    console.error("[P4] Agent 即将请求模型"); // 新增
     const response = await streamFunction(config.model, llmContext, {
```

`git diff --stat`：`packages/agent/src/agent-loop.ts | 2 ++`，只改了一个文件、新增两行。

## 2. 任务二 重新编译并启动

在仓库根目录（有根 `package.json`）执行：

```powershell
npm run build
```

![重新编译](images/p4-03-build.png)

*图 3（S3）`npm run build` 依次构建各包，最后 `Built packages\coding-agent\dist\bundle (56 files, 8.3 MiB)` 并返回命令提示符；紧接着执行 `"exit code: $LASTEXITCODE"` 得到 `exit code: 0`。*

构建成功后直接启动编译产物（课程要求的 `dist/cli.js` 入口）：

```powershell
node .\packages\coding-agent\dist\cli.js
```

![启动编译产物](images/p4-04-tui.png)

*图 4（S4）执行 `node .\packages\coding-agent\dist\cli.js` 后 Pi 交互界面成功打开：`pi v0.86.1`，并列出 `[Context] AGENTS.md`、`[Skills]`、`[Prompts]`、`[Extensions]`；底部状态栏为仓库目录 `pi-hunnu-2026 (main)`。*

说明：交互界面里 stderr 日志会和 TUI 画面混在一起、很快被重绘覆盖。为了让两行日志和模型回复都能被完整记录，第 3 节的两次会话改用同一个编译产物的非交互模式（`-p`，一次性输出后退出）执行——它和交互模式走**同一条 `agent-loop.ts` 代码路径**，日志位置完全相同；图 4 已经单独证明了交互界面能正常打开。

## 3. 任务三 对比两次运行

在仓库根目录创建 `practice4.txt`，写入一行实验代号：

```text
代号 RIVER-731-QZ
```

（文件同时保存在 `images/practice4.txt`。）

### 3.1 会话 A：直接问答

输入：

```text
请直接用一句话解释什么是 Git 分支。
```

实际记录（图 5）：

```text
[P4] Agent 即将请求模型
Git 分支是一条独立的开发线路，让你在不影响主线代码的前提下并行修改、试验或协作，之后再合并回去。
```

### 3.2 会话 B：读取文件

输入：

```text
请用 read 工具读取当前目录的 practice4.txt，并告诉我文件中的实验代号。
```

实际记录（图 5 下半部分）：

```text
[P4] Agent 即将请求模型
[P4] 工具结果已加入上下文
[P4] Agent 即将请求模型
文件中的实验代号是：**RIVER-731-QZ**
```

![两次会话的日志与结果](images/p4-07-session-b.png)

*图 5（S5、S6）同一个终端里依次执行两次会话：先 `Get-Content practice4.txt` 显示文件里的代号，随后是会话 A（只有一条"即将请求模型"，直接给出回答），再是会话 B（"即将请求模型 → 工具结果已加入上下文 → 即将请求模型"，最后给出 `RIVER-731-QZ`）。*

单独看会话 A 的截图：

![会话 A](images/p4-06-session-a.png)

*图 6（S5）会话 A：输入指令、一条 `[P4] Agent 即将请求模型` 日志、模型最终回复（没有出现"工具结果已加入上下文"，说明没有调用工具）。*

### 3.3 两次对比

| 项目 | 会话 A（直接问答） | 会话 B（读取文件） |
|---|---|---|
| 输入指令 | 请直接用一句话解释什么是 Git 分支。 | 请用 read 工具读取当前目录的 practice4.txt，并告诉我文件中的实验代号。 |
| 是否调用工具 | 否 | 是，`read` 读取 `practice4.txt` |
| `[P4] Agent 即将请求模型` | 1 次 | 2 次 |
| `[P4] 工具结果已加入上下文` | 0 次 | 1 次 |
| 进入的模型调用轮数 | **1 轮** | **2 轮** |
| 最终回复 | Git 分支的定义（模型自身知识） | 文件中的实验代号 `RIVER-731-QZ`（来自工具结果） |

## 4. 运行流程说明

### 4.1 谁实际读了文件？

**`read` 工具**读的，不是模型读的。会话 B 里日志的顺序说明了这一点：第一次"即将请求模型"之后，模型返回了一个工具调用请求（read `practice4.txt`），于是 Agent 退出这一轮、执行 `executeToolCalls`，由 `read` 工具在本地文件系统里读取文件（`packages/coding-agent/src/core/tools/read.ts` 用 `fs.promises.readFile` 读成 Buffer 再转 UTF-8 文本），执行完把结果包装成工具结果消息，`currentContext.messages.push(result)` 写入上下文，于是打印"工具结果已加入上下文"，然后循环进入下一轮"即将请求模型"。

模型本身只看到文本，它没有文件系统访问能力；它唯一能做的是"请求调用 read 工具"，实际读盘的是 Agent 进程里的工具代码。

### 4.2 下一轮模型请求多带了什么？

多带了一条**工具结果消息**：`practice4.txt` 的完整文本内容（`代号 RIVER-731-QZ`），以及这次工具调用本身的 `tool_call_id`、工具名等元数据，都以消息形式追加进了 `currentContext.messages`。所以第二轮请求的 messages 是：

```text
[system] ...    →  [user] 请用 read 工具读取...  →  [assistant] (tool_call: read practice4.txt)
                                                      →  [tool] 代号 RIVER-731-QZ   ← 新增的这一条
```

第二轮请求后模型才能回答出代号。会话 A 因为没有工具结果，只有一轮请求，模型只能用自己的知识回答。

### 4.3 简图：coding-agent、agent、ai 与远程模型服务

```mermaid
graph LR
  U["用户输入<br/>TUI 输入框 onSubmit"] --> CA["coding-agent<br/>interactive-mode / main"]
  CA --> AG["agent<br/>runLoop / streamAssistantResponse"]
  AG -->|"1. 请求模型<br/>(llmContext: messages)"| AI["ai<br/>streamFunction → provider adapter"]
  AI -->|"2. HTTPS 流式请求"| RM["远端模型服务<br/>(DeepSeek API)"]
  RM -->|"3. 回复 / tool_call"| AI
  AI --> AG
  AG -->|"4. 执行工具调用"| TOOL["read 工具<br/>coding-agent/core/tools/read.ts"]
  TOOL -->|"5. 文件内容"| AG2["agent<br/>push(result) 写入上下文"]
  AG2 -->|"6. 第二轮请求（上下文 + 工具结果）"| AI
  AG -->|"7. 文本回复"| CA
  CA --> U
```

图中两次穿过 `ai` 的箭头就是两行 `[P4] Agent 即将请求模型` 的位置；`[P4] 工具结果已加入上下文` 在第 5→6 步之间。

## 5. 结论

1. **何时请求模型**：每一轮 agent loop 在把当前上下文交给模型前请求一次；一次用户输入可能触发多轮，取决于模型是否要求调用工具。
2. **工具结果如何进入下一轮**：工具执行完被包装成消息 `push` 进 `currentContext.messages`，下一轮请求自然带上它——这就是日志"工具结果已加入上下文"紧跟"即将请求模型"的原因。
3. **两次会话的差别**：A 是 1 轮请求、0 次工具；B 是 2 轮请求、1 次 read 工具调用；B 的答案来自文件内容而不是模型记忆。
