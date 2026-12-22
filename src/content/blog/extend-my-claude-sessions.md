---
title: '我想延长我的 Claude 会话（完整指南）'
description: 'hooeem 的完整指南：Claude 的用量上限和“失忆”是同一个问题——每次新会话都要重新交代背景。解法是把吃 token 的处理外包给 Google 的 NotebookLM，用开发者 Teng Ling 逆向其内部协议发布的开源 CLI notebooklm-py 做桥梁，再配上 Claude Code 的技能系统。文中给出安装方法、技能用法、四个工作流（零 token 研究、用网络研究构建专家智能体、跨会话持久记忆、Obsidian 可视化知识管理）、风险提醒和全部命令速查。'
contentKind: translation
source:
  title: 'I want to extend my Claude sessions (full guide)'
  url: 'https://x.com/hooeem/status/2042293751805329445'
  publishedDate: '2026-04-10'
  author:
    name: 'hoeem'
    url: 'https://x.com/hooeem'
pubDate: '2026-12-22'
category: '翻译'
tags: ['Claude Code', 'NotebookLM', 'AI Agent', '技能']
draft: false
---

本文译自 hoeem（[@hooeem](https://x.com/hooeem)）2026 年 4 月 10 日发表在 X 上的文章。[英文原文](https://x.com/hooeem/status/2042293751805329445)

Claude 又提示用量上限了，要等到晚上 7 点才重置。这篇文章给出 4 种绕开/缓解这一限制的方法。

问题出在 Claude 的“失忆”：每次新会话都要重新交代背景，重复消耗 token，结果真正能高效工作的窗口只有约 30–45 分钟。

解决方案的主线是：开发者 Teng Ling 逆向了 NotebookLM 的内部协议，发布了开源 CLI 工具 `notebooklm-py`；把它和 Claude Code 的技能（skill）系统结合，就得到一个能把繁重处理外包出去的 AI 工作流。本文会手把手讲清安装和多种工作流。目录如下，可以用 Ctrl+F 跳到想看的部分：

1. 引言（你已经读完了）
2. Claude Code 到底是什么
3. NotebookLM 能带来什么
4. 搭建桥梁（安装）
5. 教 Claude Code 使用 NotebookLM
6. 四个让这套搭建值得一试的工作流
7. 可能出什么问题（及注意事项）
8. 快速参考：你需要的全部命令
9. 接下来可以探索什么

## Claude Code 到底是什么

如果你只用过聊天界面的 Claude，Claude Code 是完全不同的东西：它运行在终端里，能读取整个代码库、写文件、跑脚本、派生子智能体（sub-agents），并自主完成多步骤任务。

真正的问题在计费模式：喂给 Claude 的每一点上下文都烧 token；在 Pro 计划（每月 20 美元）下很快撞到上限。比如让 Claude 分析 30 份文档、交叉比对结论再产出报告，在本地做会迅速耗尽额度。

因此需要一座“桥梁”：把吃 token 的处理环节移到别处，只让 Claude 做编排与收尾。

## NotebookLM 能带来什么

NotebookLM 是 Google 的 RAG（检索增强生成）研究工具：上传文档后，它基于这些来源回答问题，答案带引用、锚定在原文上，而不是凭空生成。

关键数字：

- 免费层：每个笔记本最多 50 个来源
- Pro 层：每个笔记本最多 300 个来源
- 成本：处理本身免费（不消耗 Claude 的 token 预算）

支持的来源类型很广：PDF、网页链接、YouTube 视频、Google Docs、粘贴的文本、音频，甚至图片；处理在 Google 的基础设施上完成，不占用 Claude 额度。

局限在于没有官方 API：它只是浏览器工具，无法脚本化、自动化，也无法接入其他系统。这正是 `notebooklm-py` 要解决的问题——给 NotebookLM 补上可编程的命令行入口。

## 搭建桥梁（安装）

前置条件：Python 3.10 或更高版本、一个 Google 账号、一个终端；支持 macOS、Linux 和 Windows。

安装方式很简单：打开 GitHub 仓库 [teng-lin/notebooklm-py](https://github.com/teng-lin/notebooklm-py)，照仓库说明操作即可（具体命令见文末快速参考）。

## 教 Claude Code 使用 NotebookLM

桥梁装好后，还需要让 Claude 知道如何使用它，办法是技能（skills）。

30 秒讲清技能：一个技能是保存在 `SKILL.md` 文件里的一组指令，Claude 在遇到匹配任务时读取并遵循；技能遵循开放标准，可跨 Claude Code、Cursor、Gemini CLI、Codex 等工具使用。

技能存放位置分两类：

- 个人技能：对所有项目可用，放在 `~/.claude/skills/<skill-name>/SKILL.md`
- 项目技能：只作用于单个仓库，可通过 Git 分享给团队，放在 `.claude/skills/<skill-name>/SKILL.md`
- 优先级：两者同名时，项目级覆盖个人级

安装 NotebookLM 技能：

```bash
notebooklm skill install
```

它会部署到两个位置：`~/.claude/skills/notebooklm/`（供 Claude Code 使用）和 `~/.agents/skills/notebooklm/`（供其他智能体工具使用）。检查状态：

```bash
notebooklm skill status
```

装好后，Claude 就理解如何创建笔记本、上传来源、发起查询和生成成品。每个技能在文件头有描述，Claude 启动时读取全部可用描述，遇到匹配请求时自动选用；你也可以直接用 `/notebooklm` 手动调用。

想自定义技能，可以用 Anthropic 发布的 `skill-creator` 这个“元技能”：在 Claude Code 里调用 `/skill-creator`，它会访谈你的需求、生成技能文件并帮你测试。从“我想要一个能做 X 的技能”到一个可运行、经测试的技能只需几分钟，无需手动写 YAML。

## 四个让这套搭建值得一试的工作流

安装只是无聊的部分，真正的价值在这四个工作流。

### 工作流 A：零 token 研究

问题：想让 Claude 分析 30 份以上文档，本地处理会摧毁 token 预算。解法：Claude 只负责编排，NotebookLM 负责实际处理，且免费。

1. 收集来源：PDF、网页文章、YouTube 字幕稿等都可以；从 YouTube 取材时可用 yt-dlp 之类工具先拿到字幕/文本。
2. 由 Claude 创建一个笔记本：

```bash
notebooklm create "My Research Project"
```

3. 由 Claude 上传全部来源（免费层上限 50 个，对多数项目足够）：

```bash
notebooklm source add "./transcript-1.md"
notebooklm source add "https://example.com/article"
notebooklm source add "./research-paper.pdf"
```

4. 由 Claude 向 NotebookLM 提问，而不是本地处理。Google 的 Gemini 引擎在全部已上传文档上处理查询，返回有依据、带引用的答案：

```bash
notebooklm ask "what are the three most important themes across all sources?"
```

5. 由 Claude 生成成品，生成后直接下载到本机：

```bash
notebooklm generate slide-deck
notebooklm generate flashcards --quantity more
notebooklm generate mind-map
```

6. 由 Claude 做最后润色：在本地精修原始成品，如编辑幻灯片、重排表格、把结论整合进最终交付物。

算一笔账：昂贵的分析工作发生在 Google 的基础设施上，Claude 的 token 只保留给编排与润色，同样的额度能撑得久得多。

### 工作流 B：用网络研究构建专家级 AI 智能体

问题：想为某个垂直领域（比如 B2B 外向销售）打造定制 AI 智能体，但空泛的提示词只能得到空泛的结果。解法：用 NotebookLM 的 Deep Research（深度研究）自主从网络搜集专家知识，再把成果结构化成技能。

1. 在 NotebookLM 里跑 Deep Research：在浏览器打开 NotebookLM，选择 “web” 来源类型，输入具体的查询（例如查询高级 B2B 多渠道外向销售策略、留存循环与再触达序列）。Deep Research 会自主爬取数百个页面、阅读文档与指南，并汇编成来源集。
2. 用 DBS 框架整理输出：让 NotebookLM 把发现归入三个桶：
   - direction（方向）：分步骤逻辑、决策树、错误恢复；成为 `SKILL.md` 的核心。
   - blueprints（蓝图）：静态参考资料，如模板、语气规范、分类规则；成为技能的支持文件。
   - solutions（解决方案）：需要确定性代码而非 AI 推理的任务，如 API 调用、数据格式化、计算。
3. 交给 skill-creator：复制 DBS 整理结果，粘贴进 Claude Code，调用 `/skill-creator`，由 Claude 搭好整个技能脚手架。
4. 测试并部署：skill-creator 用生成的提示词对新技能做压力测试，展示结果，并让你迭代修正。

结果：从一个模糊概念，得到一个有真实网络研究支撑、可运行的专家级 AI 智能体，而不是凭空编造的提示词。

### 工作流 C：跨会话持久记忆

问题：花三小时教会 Claude 你的架构偏好、命名规范和项目背景，关掉会话后它全忘了，下次从零开始。解法：建立一个 “wrap-up”（收尾）仪式，自动提取每次会话的收获，存进一个持久的 NotebookLM 笔记本。

1. 安装一个 `/wrap-up` 技能，指示 Claude 复盘当前会话并提取三类内容：你做出的纠正（Claude 搞错过的事情）；会话中涌现的成功模式；未解决的问题或待跟进事项。
2. 配置它上传到 NotebookLM：不只是保存本地文件，而是把摘要推送进一个专用的 “Master Brain”（主脑）笔记本：

```bash
notebooklm use <master-brain-notebook-id>
notebooklm source add "./session-summary-2026-04-06.md"
```

3. 每次关闭会话前运行 `/wrap-up`：Claude 复盘对话、提取洞见、格式化并上传。
4. 在 `CLAUDE.md` 里加一条检索指令：这是 Claude 每次会话开始时读取的配置文件，示例大意是——在回答有关项目架构、历史决策或个人偏好的问题之前，先查询 Master Brain 笔记本。
5. 这样 Claude 就有了记忆：数周下来，Master Brain 累积数百份会话摘要，NotebookLM 全部索引，Claude 可随时检索。

结果：AI 智能体实际上记住了所有事，而存储与检索都跑在 Google 的免费基础设施上。

### 工作流 D：用 Obsidian 做可视化知识管理

问题：Claude 生成的研究文档、会话摘要、分析文件堆在文件夹里，看不见也难管理。解法：从 Obsidian 库（vault）内部运行 Claude Code，让它创建的一切立刻在可视化界面中可见。Obsidian 是免费的笔记应用，完全基于本地 Markdown 文件运行，把笔记显示成交互式图谱/网络。

1. 从 vault 根目录启动 Claude Code，这样 Claude 对整个笔记库有完整的读写权限：

```bash
cd ~/Documents/MyVault
claude
```

2. 在 vault 根目录创建 `CLAUDE.md`，作为 Claude 管理该库的操作手册，定义文件夹结构（研究笔记放哪、日志放哪）、新笔记必填的元数据（日期、标签等）以及其余归档与命名规范。
3. 为 vault 操作构建自定义技能，例如：
   - `/research <topic>`：Claude 查询 NotebookLM、下载结果，并按规范在 vault 中创建带正确元数据的笔记
   - `/daily-brief`：生成每日简报类笔记
   - `/log-decision`：记录决策类笔记
4. 实时精修：Claude 创建文件时，你能在 Obsidian 里实时看到它们出现；如果它把笔记分错类或漏了标签，当场纠正即可。

结果：一个活的、不断生长的知识库，Claude 按你的规范归档、打标签并连接信息。

## 可能出什么问题（及注意事项）

这套搭建很强大，但建立在一个明天就可能失效的工具之上。需要注意：

1. **非官方 API 意味着没有保障**：`notebooklm-py` 逆向的是 Google 的内部协议，Google 并不认可；如果 Google 改动协议，工具可能随时失效。把它当作高级用户的生产力工具，而不是生产基础设施。
2. **遵守 Anthropic 的使用政策**：自动化工作流应使用官方 Claude Code 客户端并配合适当的计费方式，不要用这套方法绕过其政策边界。
3. **英国与欧盟数据驻留**：如果处理客户保密或受监管数据，要意识到 Claude 的消费级工具在境外处理数据，NotebookLM 同理；合规场景需先评估数据驻留要求。
4. **保护你的 cookie 文件**：`storage_state.json` 里存有有效的 Google 会话 cookie，任何拿到该文件的人都能访问你的 Google 账号；绝不能提交到公开仓库，要像对待密码一样保管。
5. **cookie 会过期**：预期需要定期重新认证；如果命令开始报认证错误，重新运行登录命令即可，只需约 30 秒：

```bash
notebooklm login
```

## 快速参考：你需要的全部命令

安装工具：

```bash
pip install "notebooklm-py[browser]"
```

安装浏览器引擎：

```bash
playwright install chromium
```

登录 Google：

```bash
notebooklm login
```

通过 Edge 登录（SSO）：

```bash
notebooklm login --browser msedge
```

检查认证状态：

```bash
notebooklm auth check --test
```

创建笔记本：

```bash
notebooklm create "Project Name"
```

选择/切换笔记本：

```bash
notebooklm use <notebook_id>
```

查看笔记本元数据：

```bash
notebooklm metadata --json
```

添加来源：

```bash
notebooklm source add "./file.md"
```

添加网络研究来源：

```bash
notebooklm source add-research "AI trends"
```

提问：

```bash
notebooklm ask "Your question"
```

生成幻灯片：

```bash
notebooklm generate slide-deck
```

生成闪卡：

```bash
notebooklm generate flashcards --quantity more
```

生成思维导图：

```bash
notebooklm generate mind-map
```

生成音频概览：

```bash
notebooklm generate audio "make it engaging" --wait
```

生成视频：

```bash
notebooklm generate video --style whiteboard --wait
```

生成数据表：

```bash
notebooklm generate data-table "compare key themes"
```

生成测验：

```bash
notebooklm generate quiz --difficulty hard
```

生成信息图：

```bash
notebooklm generate infographic --orientation portrait
```

下载成品（以音频为例）：

```bash
notebooklm download audio ./podcast.mp3
```

下载闪卡（JSON 格式）：

```bash
notebooklm download flashcards --format json ./cards.json
```

安装 Claude Code 技能：

```bash
notebooklm skill install
```

检查技能状态：

```bash
notebooklm skill status
```

## 接下来可以探索什么

1. **建个人技能库**：每个重复性工作流都是候选；用 skill-creator 把流程打包一次，之后反复复用。
2. **逛技能生态**：社区已在 Anthropic 官方 GitHub 仓库等处发布数千个技能，可以直接借用现成的。
3. **与 MCP 服务器结合**：Model Context Protocol 让 Claude Code 能与 GitHub、Slack、数据库等外部服务对话；与 NotebookLM 桥梁组合后，Claude 能触达的范围进一步扩大。
4. **加 Obsidian 插件**：如 Dataview 做跨笔记动态查询、Templater 做自动化笔记模板，与上述工作流叠加使用。

本文是作者边研究边写成的，参考来源包括 Jack Roberts、Chase、Universe of AI 和 Teng Ling。
