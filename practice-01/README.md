# 实践课1：Pi Agent 安装与使用

本报告记录 Pi 客户端在本机的安装、模型配置与一次完整的基础功能练习：启动、会话、模型与思考级别切换、`@` 引用代码文件、粘贴图片识别、安装并调用一个插件，以及（选做）把一个 PPT Skill 装进项目目录并验证发现与调用。文中截图均为本机实际操作时截取。

## 基本信息

| 项目 | 内容 |
|---|---|
| 姓名 / 拼音 | 占竞 / zhanjing |
| 学号 | 202430224058 |
| GitHub 登录名 | Jing-Zhan |
| 个人作业仓库 | <https://github.com/Jing-Zhan/pi-agent-practice-1> |
| 小组组织仓库 | <https://github.com/Learning-Rate-LR/pi-hunnu-2026> |
| 实践目录 | `D:\大三上作业\系统设计与分析\pi-test`（练习用）、`D:\大三上作业\系统设计与分析\pi-ppt`（Skill 练习用） |
| 客户端版本 | Pi 1.7.0（全局安装）；实验环境 Node.js v24.14.0、npm 11.9.0 |

## 1. 任务一 本地安装并启动（S1）

安装命令来自官方仓库说明，在 PowerShell 中执行：

```powershell
powershell -c "irm https://pi.dev/install.ps1 | iex"
```

安装器输出摘要：

```text
Downloading managed installer release metadata
Downloading managed installer package.json for Pi 1.7.0
Installing managed Pi dependencies
added 122 packages in 1m
Verifying managed Pi 1.7.0
Activating managed Pi 1.7.0
Pi was installed successfully.
Pi was installed, but your shell is not using that install yet.
Added C:\Users\zj\.pi\agent\bin to your user PATH.
```

安装完成后新开终端（或按提示把目录加进当前 `PATH`），在练习目录里启动：

```powershell
mkdir pi-test
cd pi-test
pi
```

![Pi 已启动](images/p1-01-started.png)

*图 1（S1）Pi 1.7.0 已在 `pi-test` 目录启动：标题栏为 `π - pi-test`，界面首行显示版本 `v1.7.0`，底部状态栏显示当前工作目录 `D:\大三上作业\系统设计与分析\pi-test` 与当前模型 `deepseek-v4-pro • high`。*

说明：本次安装的是**客户端**，不是把模型权重下载到本机；Pi 通过 API 调用远端模型服务。

## 2. 任务二 配置模型并完成一次会话（S2）

本次用 API Key 方式配置：把 DeepSeek 的 API Key 放进环境变量 `DEEPSEEK_API_KEY` 后再启动 Pi（源码 `packages/ai/src/env-api-keys.ts` 里定义了各 provider 支持的环境变量名，Pi 启动时会自动识别已配置的 provider）。界面里 `/login` 也可以完成同样的配置；本机采用环境变量的原因见文末"补充说明"。

配置好后发送一条最简单的消息：

```text
你好
```

![一次完整会话](images/p1-02-session.png)

*图 2（S2）本人发出的提示词"你好"、模型的实际回复，以及底部状态栏的当前模型信息 `deepseek-v4-pro • high`；正文中还显示了模型的思考块与 token 统计。*

## 3. 任务三 切换模型与模型思考级别（S3）

### 3.1 模型切换

输入 `/model` 打开模型选择器（快捷键 Ctrl+L）：

![模型选择器](images/p1-03-model-list.png)

*图 3（S3 切换前）选择器里列出当前已配置 provider 的模型：`✓ deepseek-v4-pro [deepseek]`（当前使用）与 `deepseek-flash (DeepSeek V4.1 Flash) [deepseek]`，并提示"Only showing models from configured providers. Use /login to add providers."。*

在选择器里输入 `flash` 过滤，回车选中：

![过滤后选中 deepseek-flash](images/p1-04-model-filter.png)

*图 4 过滤出 `deepseek-flash` 后回车确认。*

切换后界面回显 `Model: deepseek-flash`，状态栏同步变为 `deepseek-flash • high`：

![模型已切换](images/p1-05-model-switched.png)

*图 5（S3 切换后）模型由 `deepseek-v4-pro` 变为 `deepseek-flash`。*

切换后继续会话，确认仍可正常问答：

![切换后的会话](images/p1-06-after-switch.png)

*图 6 切换模型后提问"请用一句话解释什么是持续集成。"，`deepseek-flash` 正常回答。*

### 3.2 思考级别切换

输入 `/thinking` 打开思考级别选择器：

![思考级别选择器](images/p1-07-thinking-list.png)

*图 7（S3 切换前）可选项为 `off / low / high / max`，当前 `✓ high`（Deep reasoning ~16k tokens）。*

选一个更低的级别（本次选 `off`）后，界面回显 `Thinking level: off`，状态栏右侧显示 `thinking off`：

![思考级别已切换](images/p1-08-thinking-after.png)

*图 8（S3 切换后）思考级别由 `high` 变为 `off`。*

### 3.3 记录与取舍

| 项目 | 切换前 | 切换后 | 依据 |
|---|---|---|---|
| 模型 | `deepseek-v4-pro` | `deepseek-flash` | 图 3、图 5 |
| 思考级别 | `high`（Deep reasoning ~16k tokens） | `off`（No reasoning） | 图 7、图 8 |

选择理由：

- **模型**：`deepseek-flash` 响应更快，适合日常问答与小改动；`deepseek-v4-pro` 更适合需要长推理的任务。另外 `deepseek-flash` 支持图片输入，而 `deepseek-v4-pro` 不支持（见第 4 节 B 小节的实际观察）。
- **思考级别**：任务越复杂，越值得用高思考级别；简单问题用 `off`/`low` 能明显减少等待时间和 token 消耗。本次为了做对照演示选了最低档。

## 4. 任务四 引用代码文件与粘贴图片（S4、S5）

### A 用 `@` 引用代码文件

在 `pi-test` 目录创建 `hello.py`：

```python
def add(a, b):
    return a + b

print(add(2, 3))
```

在同一个目录启动 `pi`，输入 `@` 后继续输入文件名，候选列表会过滤出 `hello.py`；选中文件后输入提示词：

```text
@hello.py 请解释 hello.py 的功能，说明运行后输出什么。只解释，不修改文件。
```

![引用 hello.py](images/p1-09-at-file.png)

*图 9（S4）输入框中通过 `@` 引用的文件名 `@hello.py` 与完整提示词。*

![引用结果](images/p1-10-at-file-reply.png)

*图 10（S4）Pi 实际执行了 `read D:/大三上作业/系统设计与分析/pi-test/hello.py:1-200`，并解释：`add(a, b)` 返回两数之和，`print(add(2, 3))` 输出 `5`；回复里给出"运行 `python hello.py` 会打印 5"。*

要点：`@` 的作用是**选中并引用文件**，只打出 `@` 而没有选中文件不算完成引用；从截图可见 Pi 之后确实调用了 read 工具读取该文件。

### B 粘贴一张小图片

准备一张 200×200 的图片（蓝色方块 + 白色数字 7），先复制到剪贴板：

![原始小图片](images/pasted-7.png)

*图 11 粘贴测试用的原图（200×200，蓝底白字 7），保存在仓库中便于核对识别结果。*

切换到**明确支持图片输入**的模型（本次为 `deepseek-flash`），在 Pi 输入区按 **Ctrl+V** 粘贴（本机 `Alt+V` 无反应，`/hotkeys` 显示绑定为 `Alt+V/Ctrl+V`）：

![粘贴后的输入区](images/p1-11-image-pasted.png)

*图 12（S5）粘贴后输入区出现图片附件对应的本地临时文件路径 `C:\Users\zj\AppData\Local\Temp\pi-clipboard-*.png`，说明图片已作为附件加入消息。*

发送提示词：

```text
请描述图片中的颜色、形状和数字。
```

![图片识别结果](images/p1-12-image-reply.png)

*图 13（S5）Pi 读取该图片附件后回答：背景纯蓝色（约 #3B6BE0）、前景白色、形状为正方形色块、数字为 7，并说明"蓝底白字 7"。*

补充观察（不影响结论，如实记录）：

- 用 `deepseek-v4-pro` 粘贴同一张图时，界面提示 `[deepseek-v4-pro does not support images; it saw a placeholder instead]`，说明**图片输入依赖模型能力**，必须先换到支持图片的模型，与课程文档的提示一致。
- 本机 `Alt+V` 未触发粘贴，改用 Ctrl+V 后成功；`/hotkeys` 中的绑定为 `Alt+V/Ctrl+V — Paste files on macOS, images, or text from clipboard`。

## 5. 任务五 安装并使用一个插件（S6）

从 <https://pi.dev/packages> 选择 `pi-web-access`（网页抓取插件），在 `pi-test` 目录执行安装命令：

```powershell
pi install npm:pi-web-access
```

![安装插件](images/p1-13-plugin-install.png)

*图 14（S6）`pi install npm:pi-web-access` 输出 `added 211 packages in 43s`、`Installed npm:pi-web-access`。*

退出原会话后重新启动 `pi`，启动信息中出现插件加载项：

![插件已加载](images/p1-14-plugin-loaded.png)

*图 15（S6）重启后的 `[Extensions] pi-web-access:dist`。*

试用插件的最小功能——抓取网页标题：

```text
请获取 https://example.com 的页面标题，只回答标题本身。
```

![插件调用结果](images/p1-15-plugin-call.png)

*图 16（S6）Pi 调用 `fetch` 工具访问 `https://example.com`（返回 577 字符），从 HTML 的 `<title>` 得到结果并回答 `Example Domain`。*

说明：加载成功与联网功能可用是两件事，本次两者都有证据；插件装在**用户级**（未加 `-l`），对当前用户的所有项目可用。

## 6. 选做：把 PPT Skill 安装到项目目录并验证（S7、S8）

按课程文档的示例，把 `anthropics/skills` 仓库 `skills/pptx` 目录完整放到练习项目的 `.pi/skills/pptx`。本次用 git 稀疏检出固定 commit，比让 AI 逐文件下载更稳（源提交 `2c5958ecac7cee2b583967a2c4981d0f4a75c579`）：

```powershell
git init; git remote add origin https://github.com/anthropics/skills.git
git fetch --depth 1 origin 2c5958ecac7cee2b583967a2c4981d0f4a75c579
git sparse-checkout set skills/pptx; git checkout FETCH_HEAD
# 再把 skills/pptx 复制为 <项目>\.pi\skills\pptx
```

目录结构（共 56 个文件）：

```text
D:\大三上作业\系统设计与分析\pi-ppt\
  .pi\
    skills\
      pptx\
        SKILL.md
        LICENSE.txt
        scripts\
          thumbnail.py
          add_slide.py
          clean.py
          ... (office\ 等子目录)
```

![Skill 目录结构](images/p1-16-skill-files.png)

*图 17（S7）项目目录下 `.pi\skills\pptx` 的顶层文件（SKILL.md、LICENSE.txt、scripts）与 `scripts` 里的脚本清单。*

在该目录重新启动 `pi`，启动信息里出现已发现的技能：

![Skill 已被发现](images/p1-17-skill-discovered.png)

*图 18（S8）状态栏显示工作目录 `pi-ppt`，`[Skills] find-skills, pptx` 说明 pptx 已被发现。*

显式调用该 Skill：

```text
/skill:pptx 请说明这个 Skill 的名称、用途和所在目录，不要再创建文件。
```

![Skill 调用](images/p1-18-skill-call.png)

*图 19（S8）`/skill:pptx` 调用后，Pi 说明：名称 `pptx`，用途为创建/编辑/分析 PowerPoint 文件（含 pptxgenjs 脚本、缩略图、校验脚本等），所在目录 `D:\大三上作业\系统设计与分析\pi-ppt\.pi\skills\pptx`，并确认没有创建任何文件。*

"安装成功、发现成功、调用成功、生成 PPT 成功"是四个层次，本次完成前三项；生成两页 PPT 属于选做中的选做，本次未做（未安装 pptxgenjs / LibreOffice 相关依赖）。

## 7. 补充说明

1. **为什么没有用 `/login` 而是环境变量**：本机此前没有登录过 Pi（`~/.pi/agent` 下没有 `auth.json`），而本次实验要和实践课 3 的源码版共用一个配置目录。用 `DEEPSEEK_API_KEY` 环境变量配置的好处是：客户端与源码版都能直接识别、不会把密钥写进任何被提交的文件。`/login` 的入口与"Sign in with an API key"流程在文档里有说明，本次未走该路径。
2. **本机装了两个 Pi**：全局客户端 `pi`（1.7.0，本次实践课用）与源码构建产物 `node .\packages\coding-agent\dist\cli.js`（0.86.1，实践课 3/4/5 用）。两者共用 `~/.pi/agent` 配置目录，但程序入口不同。
3. **截图不含密钥**：所有截图里都不出现 API Key、`auth.json` 或授权回调地址。
4. **已知环境限制（如实记录）**：本机 `pi` 的 bash 工具不可用（提示 `the Git for Windows installation of git.exe on PATH` 未找到可用的 bash），因此所有演示都使用 read / fetch 这类不依赖 bash 的工具；这不影响本次六项任务的验收。
