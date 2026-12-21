---
title: 'AI Agent 评测资源大全'
description: 'Bilgin Ibryam 整理的 AI Agent 评测（evals）资源合集：写 evals 可能成为 2027 年最抢手的 AI 技能之一。合集分三部分——从这里开始（入门视频、Anthropic 指南、DeepLearning.AI 与 LangChain 课程、OpenAI Cookbook 示例）、搭建与运行（Inspect AI、Arize Phoenix、Langfuse、Promptfoo、DeepEval、Braintrust）、深入阅读（书、论文与 τ-bench、SWE-bench Verified 等基准），共 20 条资源链接。'
contentKind: translation
source:
  title: 'The Ultimate AI Agent Evals Resource Collection'
  url: 'https://x.com/bibryam/status/2134269235824050429'
  publishedDate: '2026-12-19'
  author:
    name: 'Bilgin Ibryam'
    url: 'https://x.com/bibryam'
pubDate: '2026-12-22'
category: '翻译'
tags: ['AI Agent', '评测', 'evals', '资源合集']
draft: false
---

本文译自 Bilgin Ibryam（[@bibryam](https://x.com/bibryam)）2026 年 12 月 19 日发表在 X 上的文章。[英文原文](https://x.com/bibryam/status/2134269235824050429)

写 evals 可能成为 2027 年最抢手的 AI 技能之一。Agent 能生成代码、帮忙写测试，但团队仍然需要定义成功、检查失败，并核查环境中发生了什么变化。

- 开发者需要检验 agent 实际做了什么。
- QA 需要把出现过的失败变成可重复执行的检查。
- 产品经理需要定义什么才算成功。

只要你在 agent 团队工作，evals 就是你工作的一部分。下面是我学习 agent 评测时用过的资源合集，从入门讲座、示例，到书籍、论文和工具。

![AI Agent 评测资源合集封面拼贴图：五步学习路径——看、试、读、跑、质疑分数](https://substackcdn.com/image/fetch/$s_!xYu0!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F97cf7322-211c-49b1-9e66-2a586911f0b8_2400x1200.png)

## 从这里开始

- [AI Eval Concepts Explained in 15 Minutes](https://www.youtube.com/watch?v=3rl5U0cZQv0)——YouTube 视频，[@HamelHusain](https://x.com/HamelHusain)
- [Complete Beginner's Course on AI Evaluations in 50 Minutes](https://www.youtube.com/watch?v=TL527yTpxlk)——YouTube 视频，[@petergyang](https://x.com/petergyang) 与 [@amankhan](https://x.com/amankhan)
- [Demystifying evals for AI agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)——Anthropic
- [Evaluating AI Agents](https://learn.deeplearning.ai/courses/evaluating-ai-agents/lesson/yh1t6/introduction)——课程
- [Build an Agent Improvement Loop with Traces, Evals, and Codex](https://cookbook.openai.com/examples/agents_sdk/agent_improvement_loop)——OpenAI
- [Improving Agents With Evals](https://academy.langchain.com/courses/improving-agents-with-evals)——LangChain 课程
- [Building an Agentic Eval Pipeline: Battle-Tested Lessons](https://www.youtube.com/watch?v=0cBJ4X1LS1A)——YouTube 视频

## 搭建与运行

- [Inspect AI](https://inspect.aisi.org.uk/)
- [Arize Phoenix](https://arize.com/docs/phoenix)
- [Langfuse](https://langfuse.com/)
- [Promptfoo](https://www.promptfoo.dev/)
- [DeepEval](https://deepeval.com/)
- [Braintrust](https://www.braintrust.dev/)

## 深入阅读

- [Leading AI Evaluation](https://www.manning.com/books/leading-ai-evaluation)——书
- [AI Evals in Practice](https://www.oreilly.com/library/view/ai-evals-in/9798341662401/)——书
- [AI Engineering](https://www.oreilly.com/library/view/ai-engineering/9781098166298/)——书，含评测内容，[@chipro](https://x.com/chipro)
- [Who Validates the Validators?](https://arxiv.org/abs/2404.12272)——论文，[@sh_reya](https://x.com/sh_reya) 及合著者
- [AI Agents That Matter](https://arxiv.org/abs/2407.01502)——论文，[@sayashk](https://x.com/sayashk) 及合著者
- [τ-bench](https://arxiv.org/abs/2406.12045)——论文
- [SWE-bench Verified](https://www.swebench.com/verified.html)

完整版资源合集在 The Generative Programmer 上：[The Ultimate AI Agent Evals Resource Collection](https://www.thegenerativeprogrammer.com/p/the-ultimate-ai-agent-evals-resource)

感谢 [@OracleDevs](https://x.com/OracleDevs) 对本文的支持。推荐阅读他们开发者博客的这篇文章：[When to Use MCP, A2A, or Plain REST for Agent Communication](https://blogs.oracle.com/developers/when-to-use-mcp-a2a-or-plain-rest-for-agent-communication)。
