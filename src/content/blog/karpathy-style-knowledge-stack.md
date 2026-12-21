---
title: 'Karpathy 风格的知识栈：为什么我把 Hermes、MiniMax M3 和 Obsidian 放在核心'
description: 'Mr. Buzzoni 的知识管理栈：Obsidian 作记忆、Hermes 作智能体、MiniMax M3 作推理核心，合并成一个反馈回路。文中讲了为何选 M3 及其三点不足、Obsidian 与 Hermes 两层的分工、安装路径、连接 vault 的实际配置、模型层接线、可扩展的文件夹模式、值得自动化的任务与定时工作，以及端到端五步上手路径。'
contentKind: translation
source:
  title: 'Karpathy-Style Knowledge Stack: Why I Put Hermes, MiniMax M3 and Obsidian at the Core'
  url: 'https://x.com/mr_buzzoni/status/2066904909849440434'
  publishedDate: '2026-06-16'
  author:
    name: 'Mr. Buzzoni'
    url: 'https://x.com/Mr_Buzzoni'
pubDate: '2026-12-22'
category: '翻译'
tags: ['Obsidian', 'Hermes', 'MiniMax M3', '知识管理', 'AI 智能体']
draft: false
---

本文译自 Mr. Buzzoni（[@Mr_Buzzoni](https://x.com/Mr_Buzzoni)）2026 年 6 月 16 日发表在 X 上的文章。[英文原文](https://x.com/mr_buzzoni/status/2066904909849440434)

> *大多数人把笔记、模型和智能体当作三个互不相干的世界*

**这套栈把它们合并成一个反馈回路：**Obsidian 作你的记忆，Hermes 作你的智能体，MiniMax M3 作推理核心。

## 为什么“知识栈”胜过“笔记应用”

经典的个人知识管理（PKM）以三种可预测的方式崩坏：

- 笔记写一次就再也不更新
- AI 聊天很聪明但健忘——每次会话都从零开始
- 严肃工作所需的上下文不断从内存里掉出去——你的和模型的都是

**我们真正想要的是：**

- 一个本地的、可链接的、关于我们所知一切的图谱
- 一个活在那个图谱内部、而不是凌驾于它之上的智能体
- 一个能对巨大的真实上下文推理的前沿模型，而不只是两三段文字

**Hermes + MiniMax M3 + Obsidian 给你这些：**

- Obsidian——本地 Markdown 图谱，带反向链接、图谱视图，以及为个人知识库设计的插件生态
- Hermes Agent——自我改进的开源智能体，带内置学习回路、工具和长时运行的任务，运行在你自己的基础设施上
- MiniMax M3——我每天真正在 Hermes 里运行的模型。长上下文、多模态、智能体化

我选它，是因为我想要一个模型，能在一个上下文窗口里读完我的整个 vault、我的日志和一叠新的原始文章——而不用我为此拼凑一条 RAG 流水线。几个月的真实使用之后，它仍然是我的默认选择。原因见下文。

结果感觉不那么像“使用一个 LLM”，而更像慢慢训练一个第二大脑。

## 为什么我选了 M3（以及我注意到的）

> *我选 M3 不是因为某个基准测试*

**我选它，是因为我在 2025 年试过的每一个其他模型，在我的工作流里都有同样的失败模式：**

> 它总结单篇笔记没问题，但当我让它读十篇笔记、与我的 MOC（内容地图）交叉引用、再写一篇新的回去时，它就会丢掉线索

**症状总是相同的：**

- 摘要局部连贯，但全局错误
- 它引用了一个文件里其实不存在的项目
- 它用了一个来自另一套分类法的标签
- 它编造了一个指向不存在页面的 wikilink

模型很聪明。是工作流比模型大。

M3 是我试过的第一个**整个图谱装进上下文**、并在整个任务中留在那里的模型。

**真实使用中三件事脱颖而出：**

### 1. 它真的使用我的分类法

我有约 41 个标签，处于一个固定的模式中（#coin/*、#project/*、#concept/*、#solana-internal、#meta）。当我让 M3 编译一篇新笔记时，它大约 90% 的时候第一次就选对主标签。

用 200K 上下文的模型时，我大概在 60%。区别在于 M3 一次看到整个标签版图，并对它推理，而不是从几个例子猜测。

### 2. 它在长智能体循环中不丢线索

一次完整的 vault 检查（lint）是 30 多次工具调用：读 MOC、跟随 wikilink、数标签、扫描重复、写报告。

大多数模型在第 8、9 次调用左右开始漂移。M3 一直保持连贯到结束。这是最大的单一原因，让我不再每 20 分钟就轮换到一个新会话。

### 3. 它把前向引用当作特性

当我让它编译一篇笔记、而某个概念尚不存在时，M3 无论如何都会写下前向引用（Forward Reference）。

Obsidian 把它渲染为灰色链接。我每周在检查时处理那些。这比一个要么编造假笔记、要么干脆跳过链接的模型好得多。

**几个月使用后的三点诚实提醒：**

- **首次调用延迟高。**Hermes 预加载上下文。不要用前 3 秒评判 M3——给它 10 秒。
- **它会自信地写出指向不存在页面的 [[wikilink]]。**那就是上面的“前向引用”行为。只有当你跳过每周检查时，它才成为问题。
- **多模态是真的，但对于图表密集的 PDF，我仍然先用专用的视觉工具。**M3 读图片中的文字和短截图没问题。对于带图表的整页，它不是合适的工具。

这就是全部卖点。这个模型擅长的，恰好是 vault 工作流需要的：**一次读完整个图谱，并写回其中而不丢失结构。**

## 第 1 层——Obsidian 作为事实来源

Obsidian 是这套栈中无聊但关键的基础层：

- 你的知识以纯 Markdown 文件的形式存在磁盘上，而不是被锁进某人的云端
- 反向链接、图谱视图和每日笔记帮助想法聚合成簇，而不是消失在聊天记录里
- 插件把 Obsidian 变成一个可编程的文档、任务和数据集图谱，智能体可以系统地遍历它

原则很简单：

> 如果它值得保留，它首先活在 Obsidian 里

如果智能体做了有用的事，它应该最终成为一篇笔记。

一个实用的结构：

```text
/obsidian-vault
  /inbox
  /people
  /projects
  /research
    ai-agents.md
    minimax-m3-benchmarks.md
  /ai
    hermes-playbook.md
    agents-ideas.md
```

Hermes 会阅读、重构和创建这些笔记——但 vault 仍然是事实来源。

## 第 2 层——Hermes 作为自我改进的操作者

这套栈在这里不再是“带 LLM 的笔记系统”，开始表现得像基础设施。

Hermes Agent 是 [@NousResearch](https://x.com/NousResearch) 构建的自我改进 AI 智能体。

它保持一个关于你和你的工作的持久模型，从经验中创建技能，在使用中改进它们，并搜索自己过去的对话以召回相关上下文，而不是每次会话都重置。

**你可以用两种主要方式运行 Hermes：**

- 作为 Linux、macOS 或 WSL2 上的 CLI 工具
- 通过 **Hermes Desktop**——一个面向 macOS、Windows 和 Linux 的原生应用，把同一个智能体核心包进 GUI

## 安装路径

**macOS / Linux / WSL2（CLI）**

原文给出的一行安装命令，是从 Hermes 官方站点下载 install.sh 脚本并用 bash 执行（完整命令见[原文](https://x.com/mr_buzzoni/status/2066904909849440434)或 [Hermes 官网](https://hermes-agent.nousresearch.com/)）。这一行命令安装 Hermes Agent、设置环境，并暴露全局的 `hermes` 命令。

**安装之后：**

```bash
source ~/.bashrc 2>/dev/null || true
source ~/.zshrc 2>/dev/null || true
hermes
```

**Windows PowerShell（CLI）**

原文同样给出了一行 PowerShell 安装命令，从 Hermes 官方站点下载 install.ps1 并执行。Windows 安装器处理 Python 3.11、Node.js 22、ripgrep、ffmpeg 和便携式 Git Bash，然后把 `hermes` 加到你的 PATH。

**Hermes Desktop（GUI）**

如果你不想活在终端里，从[官方桌面页面](https://hermes-agent.nousresearch.com/desktop)下载 Hermes Desktop，在 macOS、Windows 或 Linux 上运行原生安装器。

- 当你想要原生 GUI 而不是 CLI 优先的设置、更简单的上手、以及无需手动 shell 引导的同一个 Hermes 核心时，用 Desktop
- 当你想要可复现性、脚本化、远程服务器/VPS 部署，以及对工具、环境变量和长时运行工作流的严密控制时，用 CLI

大多数人两者都会用：Desktop 做日常交互，CLI 做设置、自动化和远程工作。

## 架构——这套栈实际上如何拼合

清晰的心智模型：

```text
Obsidian Vault
   ↓
Hermes Agent
   ↓
MiniMax M3
   ↓
更新后的笔记、摘要、技能、定时任务
```

每一层有不同的工作：

- Obsidian 把你的笔记存为 Markdown 文件，这让它们易于索引、搜索、diff 和版本管理
- **Hermes** 是编排层——它读文件、运行工具、记住先前的工作、安排任务，并决定何时持久化有用的东西。它还可以连接到消息平台和网关
- **MiniMax M3** 是这套栈中的推理引擎。

它读大型的笔记集合、重写杂乱的笔记、跨 vault 比较文档，并处理长时运行的智能体任务，而不会忘记 20 次工具调用前上下文顶部的东西。

- 在我的工作流里，最后这一点是解锁关键：一次完整的 vault 检查、一次跨 MOC 重构，或一项 30 次调用的“把这篇文章编译成 5 节笔记并更新 3 个 MOC”任务，都能端到端保持连贯
- “MSA 架构”的说法是营销。真实体验是：我可以运行一项任务 20 分钟，模型仍然记得我在第 1 分钟让它做什么

> *Hermes 不是在取代 Obsidian。它位于你的 vault 和模型之间，把 vault 变成可行动的东西*

**一个现实的回路：**

- 你在 Obsidian 中捕获原始想法
- Hermes 读取 vault 或特定文件夹
- Hermes 把相关的笔记集发送给 MiniMax M3
- M3 重构、打标签、链接、总结或扩展材料
- Hermes 把结果作为干净的 Markdown 写回 vault

那个回路——而不是一次性聊天——才是真正的产品。

## 真实设置——把 Hermes 连接到你的 vault

把你的 Obsidian vault 放在一个普通的文件系统位置，并把那个路径暴露给 Hermes。

**macOS / Linux**

```bash
export OBSIDIAN_VAULT="$HOME/Documents/Obsidian/MainVault"
ls "$OBSIDIAN_VAULT"
```

**Windows PowerShell**

```powershell
$env:OBSIDIAN_VAULT="$HOME\Documents\Obsidian\MainVault"
Get-ChildItem $env:OBSIDIAN_VAULT
```

**现在运行 Hermes 设置向导：**

```bash
hermes setup
```

或者，走经由 Nous Portal 的最短路径（自动提供商、Tool Gateway 等）：

```bash
hermes setup --portal
```

官方文档推荐 `hermes setup` 作为主要的上手命令，`--portal` 作为与账户和提供商关联配置的捷径。

**然后验证安装：**

```bash
hermes doctor
```

`hermes doctor` 检查依赖、PATH、提供商配置，并在你开始接线模型和工具之前标出常见问题。

## 模型层——把 Hermes 接线到 MiniMax M3

Hermes 把“用哪个模型”当作一等配置，而不是硬编码的假设。你用 Hermes 本身挑选和更新模型，而不是亲手编辑配置文件。

主要命令：

```bash
hermes model
```

这打开一个模型选择流程，Hermes 列出支持的提供商和模型，让你选择暴露 MiniMax M3 的后端。

**实用的设置路径：**

1. 安装 Hermes（CLI 或 Desktop）
2. 运行 `hermes setup` 或 `hermes setup --portal`
3. 运行 `hermes model`
4. 选择让你访问 MiniMax M3 的提供商路径
5. 把它保存为你的默认长上下文模型

**如果你已经知道你的环境变量和提供商格式，你也可以用以下命令设置具体值：**

```bash
hermes config set
```

文档称 `hermes config set` 是无需手动编辑文件、写入单个配置值的受支持方法。

**在我的日常设置中，M3 是任何我原本不得不拆成多次模型调用的事情的默认选择。具体来说：**

- 读取大型笔记文件夹，其中答案取决于图谱，而不是任何单个文件
- 合并重复或重叠的笔记——这是图谱问题，不是文本问题
- 用我的声音写结构化摘要和综述（5 节模板、41 标签分类法）
- 上下文不断增长的长研究链——开放式的“编译，然后更新 3 个 MOC，再写 3 个串文想法”任务
- 代码密集的多步智能体任务，其中模型必须记住自己 20 多次调用的工具历史

我在 Hermes 里保留一个小的快速模型，用于微小的工具动作（重命名文件、查找字符串、格式化 YAML）。

对于上面的一切——M3。划分大致是：便宜模型做机械任务，M3 做推理任务。几周之后，路由变得不可见。

> ***经验法则：****用快速、便宜的模型做微小的工具动作。用 MiniMax M3 做任何依赖大上下文、结构或长推理的事情。那正是这套栈变得明显优于标准聊天的地方。*

## 工作模式——真正可扩展的文件夹

如果你想让这对真人管用，vault 结构很重要。

**一个实用的布局：**

```text
MainVault/
  Inbox/
  Projects/
  People/
  Reading/
  Daily/
  Reviews/
  AI/
    Hermes/
    MiniMax/
```

**为什么这管用：**

- *Inbox/* 捕获原始记录和粗糙的倾倒
- *Daily/* 用于低摩擦的每日日志
- *Reading/* 装来源笔记、高亮和引文
- *Projects/* 存储持久的产出和进行中的工作
- *Reviews/* 存储每周和每月的综合

当每个文件夹有清晰的工作时，Hermes 表现最好。如果你的 vault 混乱，Hermes 仍然会帮忙，但它会花更多时间解释这团乱麻，而不是改进它。

**一条简单的操作规则：**

- 人类自由地写入 Inbox/、Daily/ 和 Reading/
- Hermes 被允许总结到 Projects/、Reviews/ 和 AI/ 等主题文件夹
- 长期笔记活在稳定、可预测的文件夹里

这给了智能体权限边界，即使你从未在 YAML 中把它们正式化。

## 真正值得自动化的任务

> *最强的 Hermes 用例不是“回答一个问题”——它们是重复性的变换*

**具体例子：**

- 把昨天的每日笔记变成结构化摘要
- 把 10 篇粗糙的阅读笔记合并成一篇常青笔记
- 从项目文件夹中提取开放问题
- 从散落的笔记构建每周复盘
- 把当前笔记与旧笔记比较，突出改变了的观点

这正是 MiniMax M3 证明其价值的地方。

一个标准的短上下文模型可以很好地总结单篇笔记。M3 可以总结一个 50 篇笔记的文件夹、与我 vault 中的 10 个 MOC 交叉引用，并提议一篇 1000 词的综述，真正使用我自己的声音和标签——因为它看到了整个图谱。

**我运行最频繁的任务：**把一篇新文章丢进 raw/，让 M3 把它编译成一篇 5 节笔记（# Profile → # Context in my research → # Links into vault → # Tags → # Related），然后看着它：

- 从我的 41 标签分类法中正确挑选一个标签，
- 写 8–12 个指向现有笔记的 wikilink，
- 告诉我哪个 MOC 需要更新。

> 用 200K 模型，我大概能把其中 3 项做对

用 M3，我在一个约 500 文件的 vault 上，一次把 4 项全做对。

复利效应：我以这种风格编译的每一篇笔记，都成为 M3 为我下一个问题准备的上下文的一部分。6 个月的每周编译之后，模型“知道”我的声音、我的标签系统，以及我为哪类工作更新哪些 MOC——而无需我重新训练任何东西。

**终端里的一个典型流程：**

```bash
hermes
```

**然后，在 Hermes 内部，你要求这样的任务：**

- “读 Reading/AI Agents/ 里的一切，创建一篇合并笔记，叫 agent-architecture-overview.md”
- “扫描 Daily/ 最近 7 天，把每周复盘写进 Reviews/2026-W24.md”
- “在 Inbox/ 和 Projects/ 中找重复的想法，提议合并”

确切的措辞是灵活的，但核心想法是：每一项任务映射到真实的文件夹，并产生真实的 Markdown 产出。

## 定时与无人值守工作

Hermes 不只是为聊天而建的，也是为网关、调度器和后台执行而建的。

这很重要，因为最好的 PKM 工作流通常是异步的，而不是临时的。

**有用的定时任务：**

- 每天早上 08:00——把昨天的笔记总结成 Reviews/ 中的每日摘要
- 每周五——从 Daily/ 和 Projects/ 生成每周复盘
- 每天一次——扫描孤立笔记和结构问题
- 每晚——把新的阅读高亮变成原子笔记并链接它们

**架构转变很大：**

- 聊天回答消失
- 定时的笔记维护产生复利

随时间推移，那个复利效应正是把“只是笔记”变成真正的第二大脑的东西。

## 完整的实用路径，端到端

**1. 安装 Hermes**

macOS / Linux / WSL2：使用原文给出的一行安装命令（从 Hermes 官方站点下载 install.sh 并用 bash 执行）。

Windows：使用原文给出的一行 PowerShell 安装命令（从 Hermes 官方站点下载 install.ps1 并执行）。

Desktop：

- 从[官方桌面页面](https://hermes-agent.nousresearch.com/desktop)下载 Hermes Desktop，在 macOS、Windows 或 Linux 上运行原生安装器。

**2. 配置智能体**

```bash
hermes setup
# or
hermes setup --portal
```

**3. 验证健康**

```bash
hermes doctor
```

**4. 选择你的模型**

```bash
hermes model
```

选择暴露 MiniMax M3 的提供商路径，把它保存为长上下文工作的默认模型。

**5. 启动 Hermes，让它变得真实**

```bash
hermes
```

在这一点上，有用的第一步不是“写代码”。它是：

- 把 Hermes 指向你的 vault
- 只给它一个文件夹
- 让它产出一件干净的 Markdown 制品
- 在 Obsidian 中打开它，检查结果
- 迭代，直到这个工作流变得无聊而可靠

一旦一个回路感觉稳固，就加另一个 -> 再加另一个。这就是你把 Hermes + MiniMax M3 + Obsidian 从一个酷想法变成真正基础设施的方式。

## 如果你觉得这有用：

- 收藏这篇文章。链接会变，新仓库每周冒出来——你需要它作参考
- 点赞并转发上面的串文，帮助其他构建者逃离聊天机器人陷阱
- 想看关于 AI 架构、量化交易和智能体经济的每周深度解析，关注我：[@polydao](https://x.com/polydao)
- 加入 TG 频道：[Buzzoni Notes](https://t.me/buzzoni_notes)——我在这里分享我的原始提示词、自定义技能，以及对 X 来说太早的 alpha

> *不要只是读它。构建它。从今天开始改变你的工作流*
