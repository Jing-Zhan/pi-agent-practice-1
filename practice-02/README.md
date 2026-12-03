# 实践课2：组织建仓与源码分析

本报告基于小组组织仓库 `Learning-Rate-LR/pi-hunnu-2026`（fork 自 `earendil-works/pi`）的提交 `1e0fe20497ede31346957636d1ee38a2e61f69d0`，分析仓库里构建涉及的各个包：它们各自实现什么、`build` 做什么、彼此的直接依赖是什么，并给出模块层级与依赖关系图。

## 基本信息

| 项目 | 内容 |
|---|---|
| 姓名 / 拼音 | 占竞 / zhanjing |
| 学号 | 202430224058 |
| GitHub 登录名 | Jing-Zhan |
| 小组组织 | <https://github.com/Learning-Rate-LR> |
| 小组组织仓库 | <https://github.com/Learning-Rate-LR/pi-hunnu-2026> |
| 实际 clone 地址 | <https://github.com/Learning-Rate-LR/pi-hunnu-2026.git> |
| 提交编号 | `1e0fe20497ede31346957636d1ee38a2e61f69d0`（`main`） |

## 1. 源码获取

小组组织仓库是对教师指定上游仓库的 fork（页面显示 `forked from earendil-works/pi`，`main` 分支停在 `1e0fe20`）：

![组织仓库页面](images/p2-org-repo.png)

*图 1（S1）组织仓库页面：`Learning-Rate-LR/pi-hunnu-2026`，Public，forked from earrendil-works/pi，默认分支 `main`，最新提交 `1e0fe20`。*

本人 clone 后的仓库信息与包目录：

![clone 后的仓库信息](images/p2-repo-and-packages.png)

*图 2（S1）本机 `git remote -v` 指向小组组织仓库、分支 `main`、提交 `1e0fe20497ede31346957636d1ee38a2e61f69d0`，以及 `packages` 下的 12 个目录（agent、ai、chord、client、coding-agent、durable、evals、protocol、server、session-backends、telemetry、tui）。*

根目录的构建脚本与 `coding-agent` 的源码子目录：

![构建脚本与源码目录](images/p2-source-dirs.png)

*图 3（S1）根 `package.json` 里与构建相关的 `build`、`build:offline` 两个脚本名，以及 `packages/coding-agent/src` 下的子目录（cli、core、modes、extensions、client 等）。*

### 与作业表格的差异（按实际代码）

作业表格列出 11 个模块，其中 `schema`、`codemode`、`mcp`、`env` 在**本小组 fork 的这个提交里并不作为独立包存在**（`packages/` 下没有对应目录；`env` 只以 `packages/agent/src/harness/env` 的形式出现在 agent 包内部，不是构建单元）。本仓库实际参与根构建的是另外 11 个包，并且多出 `client`、`protocol`、`server`、`session-backends/sqlite-node` 四个包；`evals` 是私有评测包，不参与根构建。下表**以实际代码为准**，并标注与表格的对应关系。

## 2. 模块分析表

构建顺序取自根 `package.json` 的 `scripts.build`；"内部直接依赖"取自各包 `package.json` 的 `dependencies`（`@earendil-works/*`），`devDependencies` 单独标注。

| 包目录 | 包名 / 代码主要实现什么功能 | 本模块 `build` 执行什么、生成什么 | 直接依赖的内部模块 | 依据（文件/代码位置） |
|---|---|---|---|---|
| `telemetry` | `@earendil-works/pi-telemetry`：与厂商无关的遥测契约、类型化的属性/schema 工具 | `tsgo -p tsconfig.build.json`；生成 `dist/`（24 个文件） | 无 | `packages/telemetry/package.json`、`src/index.ts`（导出 `TelemetrySpan`、`TelemetryAttributeMetadata` 等类型与 `NOOP_TELEMETRY_CONTEXT`） |
| `chord` | `@earendil-works/chord`：应用组合运行时（services、复制状态、RPC、插件） | `tsgo -p tsconfig.build.json`；生成 `dist/`（96 个文件） | 无 | `packages/chord/package.json`、`src/index.ts`、`src/services`、`src/delta` |
| `tui` | `@earendil-works/pi-tui`：终端 UI 库，差分渲染 | `tsgo -p tsconfig.build.json`；生成 `dist/`（168 个文件） | 无 | `packages/tui/package.json`、`src/index.ts`（导出 `Box`、`Editor`、`Markdown` 等组件） |
| `ai` | `@earendil-works/pi-ai`：统一 LLM API，模型发现与 provider 配置 | `npm run generate-models && npm run build:offline`：先从 models.dev 拉目录生成 `src/providers/data/*.json`（gitignore），再校验数据 + `tsgo` 编译 + 把数据拷进 `dist/providers/data`；生成 `dist/`（770 个文件） | `pi-telemetry` | `packages/ai/package.json`、`scripts/generate-models.ts`（`fetch("https://models.dev/api.json")`）、`src/index.ts` |
| `durable` | `@earendil-works/pi-durable`：持久化会话/任务/文档运行时 | `tsgo -p tsconfig.build.json`；生成 `dist/`（12 个文件） | `chord`、`pi-ai` | `packages/durable/package.json`、`src/index.ts`（`MemoryStorage`、`ROOT_CONVERSATION_ID`） |
| `agent` | `@earendil-works/pi-agent-core`：通用 Agent，含 agent loop、传输抽象、状态管理、附件支持 | `tsgo -p tsconfig.build.json`；生成 `dist/`（464 个文件） | `chord`、`pi-ai`、`pi-telemetry` | `packages/agent/package.json`、`src/agent.ts`（`Agent.prompt`）、`src/agent-loop.ts`（`runLoop`、`streamAssistantResponse`） |
| `session-backends/sqlite-node` | `@earendil-works/pi-session-backend-sqlite-node`：基于 Node sqlite 的会话后端 | `tsgo -p tsconfig.build.json && node scripts/copy-migrations.mjs`；生成 `dist/`（61 个文件，含迁移脚本） | `pi-ai`、`pi-agent-core` | `packages/session-backends/sqlite-node/package.json`、`src/index.ts` |
| `protocol` | `@earendil-works/pi-protocol`：远程会话用的传输无关 CBOR 协议 | `tsgo -p tsconfig.build.json`；生成 `dist/`（32 个文件） | `chord` | `packages/protocol/package.json`、`src/framing.ts`、`src/codec.ts`、`src/cbor` |
| `client` | `@earendil-works/pi-client`：远程 pi 会话的传输无关客户端 | `tsgo -p tsconfig.build.json`；生成 `dist/`（32 个文件） | `chord`、`pi-protocol` | `packages/client/package.json`、`src/client.ts`、`src/transport.ts` |
| `server` | `@earendil-works/pi-server`：实验性的远程会话服务端 | `tsgo -p tsconfig.build.json`；生成 `dist/`（64 个文件） | `chord`、`pi-agent-core`、`pi-protocol` | `packages/server/package.json`、`src/server.ts`、`src/session-router.ts` |
| `coding-agent` | `@earendil-works/pi-coding-agent`：带 read/bash/edit/write 工具与会话管理的编码 Agent CLI（另有 TUI 交互层） | `npm run build:unbundled && node ../../scripts/build-coding-agent-bundle.mjs`：先 `tsgo` 编译出 `dist/cli.js` 等并拷贝主题/资源，再打包成单文件入口；生成 `dist/`（929 个文件）与 `dist/bundle/cli.js`（56 个文件、8.3 MiB） | 运行时：`chord`、`pi-agent-core`、`pi-ai`、`pi-tui`；开发依赖：`pi-client`、`pi-protocol`、`pi-server` | `packages/coding-agent/package.json`（`bin.pi` → `dist/bundle/cli.js`）、`src/main.ts`、`src/modes/interactive/interactive-mode.ts`、`src/core/tools/read.ts` |
| `evals` | `@earendil-works/pi-evals`（private）：评测包，不参与根构建 | `scripts.build` 未定义 | 开发依赖：`pi-ai`、`pi-coding-agent` | `packages/evals/package.json` |

补充：`packages/coding-agent/examples/extensions/*` 与 `packages/session-backends/*` 都被根 `package.json` 的 `workspaces` 纳入统一安装，但只有 `session-backends/sqlite-node` 出现在根构建链里。

## 3. 模块层级与依赖关系图

箭头方向统一为**使用方 → 被依赖方**；实线是运行时依赖（`dependencies`），虚线是仅开发期依赖（`devDependencies`）。同层划分依据是"依赖深度 + 职责"：L0 不依赖任何内部包，L1 只依赖 L0，依此类推。

```mermaid
graph LR
  subgraph L4["L4 入口层"]
    CA["coding-agent<br/>pi-coding-agent"]
  end
  subgraph L3["L3 远程会话层"]
    SRV["server<br/>pi-server"]
    CLI["client<br/>pi-client"]
  end
  subgraph L2["L2 运行装配层"]
    AG["agent<br/>pi-agent-core"]
    DU["durable<br/>pi-durable"]
    PRO["protocol<br/>pi-protocol"]
    SQ["sqlite-node<br/>session-backend"]
  end
  subgraph L1["L1 能力层"]
    AI["ai<br/>pi-ai"]
    TUI["tui<br/>pi-tui"]
  end
  subgraph L0["L0 基础层"]
    CH["chord"]
    TE["telemetry"]
  end
  subgraph DEV["不参与根构建"]
    EV["evals（private）"]
  end

  CA --> AG
  CA --> AI
  CA --> TUI
  CA --> CH
  SRV --> AG
  SRV --> PRO
  SRV --> CH
  CLI --> PRO
  CLI --> CH
  AG --> AI
  AG --> CH
  AG --> TE
  DU --> AI
  DU --> CH
  SQ --> AG
  SQ --> AI
  PRO --> CH
  AI --> TE

  CA -.->|dev| SRV
  CA -.->|dev| CLI
  CA -.->|dev| PRO
  EV -.->|dev| AI
  EV -.->|dev| CA
```

可编辑图源就是上面的 Mermaid 代码块（同一份文本可直接贴到支持 Mermaid 的编辑器里改动）。图与表的对应关系：表中每个包在图里都有一条实线依赖，`agent` 依赖 `ai`、`chord`、`telemetry` 三个内部包，是全仓库内部依赖最多的包；`ai` 只依赖 `telemetry`，所以它在 L1，比 `agent` 早构建。

## 4. 三个问题

### 4.1 根目录与子模块的 `npm run build` 分别读取什么配置、执行什么工作？

- **根目录**：在仓库根执行 `npm run build`，npm 读取**根** `package.json` 的 `scripts.build`，内容是一条用 `&&` 串起来的长命令：`cd packages/chord && npm run build && cd ../tui && npm run build && ... && cd ../coding-agent && npm run build`。它本身不编译任何代码，只负责**按顺序进入各子包并再次调用 npm**。
- **子模块**：进入子包后，`npm run build` 读取的是**该子包自己的** `package.json` 的 `scripts.build`，各不相同：
  - 大多数包是 `tsgo -p tsconfig.build.json`，即用 `@typescript/native-preview` 提供的 TypeScript 原生编译器按该包的 `tsconfig.build.json` 编译到 `dist/`；
  - `ai` 是 `npm run generate-models && npm run build:offline`，先联网生成模型目录数据，再校验 + 编译 + 拷贝数据；
  - `session-backends/sqlite-node` 在编译后还要 `node scripts/copy-migrations.mjs` 拷贝数据库迁移脚本；
  - `coding-agent` 是 `npm run build:unbundled && node ../../scripts/build-coding-agent-bundle.mjs`，先编译并拷贝主题/资源，再由打包脚本生成 `dist/bundle/cli.js`。
- 因此，`npm run build` 的行为完全由"当前目录的 `package.json`"决定，同一个命令在根目录和子包目录里做的事不同。

### 4.2 构建顺序和模块依赖有什么关系？相邻构建的模块是否一定互相依赖？

根构建顺序是：`chord → tui → telemetry → ai → durable → agent → session-backends/sqlite-node → protocol → client → server → coding-agent`。

这个顺序总体满足"被依赖方先构建"：TypeScript 编译（`tsgo`）需要先拿到依赖包的 `.d.ts`，所以依赖方不能早于被依赖方。例如 `ai` 依赖 `telemetry`，`telemetry` 在 `ai` 之前；`agent` 依赖 `ai`/`chord`/`telemetry`，三者在它之前；`coding-agent` 依赖 `agent`/`ai`/`tui`/`chord`，所以排在最后。

但**相邻构建的模块不一定互相依赖**，这一点可以逐对核对：

| 相邻的一对 | 是否依赖 | 说明 |
|---|---|---|
| `chord → tui` | 否 | `tui` 不依赖任何内部包，排第二只是因为两个都无依赖、顺序可交换 |
| `tui → telemetry` | 否 | 同上，`telemetry` 也不依赖内部包 |
| `telemetry → ai` | 是 | `ai` 的 `dependencies` 有 `pi-telemetry` |
| `ai → durable` | 是 | `durable` 依赖 `pi-ai` 与 `chord` |
| `durable → agent` | 否 | `agent` 不依赖 `durable`，它依赖 `chord`/`ai`/`telemetry` |
| `agent → sqlite-node` | 是 | `sqlite-node` 依赖 `pi-agent-core` 与 `pi-ai` |
| `sqlite-node → protocol` | 否 | `protocol` 只依赖 `chord` |
| `protocol → client` | 是 | `client` 依赖 `pi-protocol` 与 `chord` |
| `client → server` | 否 | `server` 依赖 `chord`/`agent-core`/`protocol`，不依赖 client |
| `server → coding-agent` | 是（开发依赖） | `coding-agent` 的 `devDependencies` 含 `pi-server`/`pi-client`/`pi-protocol` |

结论：构建顺序是**依赖关系的必要条件的排序**（被依赖的先构建），但反过来不成立——顺序相邻只表示"两者都就绪了才轮到下一个"，不表示两者之间有依赖。像 `chord`/`tui`/`telemetry` 这三个无内部依赖的包，先后顺序可以互换而构建结果不变。

### 4.3 一条涉及至少三个模块的依赖路径

取 `coding-agent → agent → ai → telemetry`（4 个模块，全部是运行时依赖）：

1. **`coding-agent`（pi-coding-agent）**：最外层，负责 CLI 入口与交互（`src/main.ts`、`src/modes/interactive/interactive-mode.ts`）、工具注册与执行（`src/core/tools/read.ts` 等）、会话管理与打包入口（`dist/bundle/cli.js`）。它把用户输入转换成对 Agent 的调用，并把 Agent 事件渲染成终端界面。
2. **`agent`（pi-agent-core）**：Agent 执行层，负责 agent loop（`src/agent-loop.ts` 的 `runLoop`）、上下文管理、工具调用循环与状态（`src/agent.ts` 的 `Agent.prompt`）。它决定"什么时候请求模型、什么时候执行工具、工具结果怎么回填到上下文"。
3. **`ai`（pi-ai）**：模型请求层，提供统一 LLM API：把 provider 差异（DeepSeek/OpenAI/Anthropic/Google…）收敛成同一套调用，负责模型目录、鉴权（含环境变量识别）与流式响应（`src/providers/*`、`src/api/*`）。
4. **`telemetry`（pi-telemetry）**：最底层的遥测契约，只定义 span/属性等类型与 noop 实现，被 `agent`、`ai` 用来上报事件，不包含业务逻辑。

分工可以概括为：`coding-agent` 管"界面与工具"，`agent` 管"循环与状态"，`ai` 管"模型与网络"，`telemetry` 管"可观测性"。一次用户提问的调用链就是沿这条路径向下的：界面 → agent loop → 模型请求 → 远端模型服务，工具结果再沿原路回填。

## 5. 自查

| 要求 | 对应内容 | 完成 |
|---|---|---|
| 组织仓库截图 | 图 1 | 是 |
| 本人 clone 后的仓库信息、源码目录截图 | 图 2、图 3 | 是 |
| 模块分析表（11 个模块） | 第 2 节表格（按实际 12 个包，差异已说明） | 是 |
| 模块层级与依赖关系图 + 可编辑图源 | 第 3 节 Mermaid 代码 + 图 | 是 |
| 三个问题的回答 | 第 4 节 | 是 |
