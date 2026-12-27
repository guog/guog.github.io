---
title: '用 Grok Bot 自动化任何事'
description: 'Lauren Tan 的 Grok Bot 自动化指南：自动化先是思维方式——目标加流程，再加一台替你执行的机器。先定目标，别把填表、发邮件当目标；用语音把流程脑暴给机器人，让它复述确认；教它你不假思索的判断；接上反馈让它自我改进；最后用 routine 让它自动跑起来。'
contentKind: translation
source:
  title: 'Automate Anything with Grok Bot'
  url: 'https://x.com/poteto/status/2123159537016533493'
  publishedDate: '2026-11-19'
  author:
    name: 'Lauren Tan'
    url: 'https://x.com/poteto'
pubDate: '2026-12-27'
category: '翻译'
tags: ['Grok Bot', '自动化', 'AI Agent', '提示词']
draft: false
---

> 本文译自 [Lauren Tan](https://x.com/poteto) 2026 年 11 月 19 日发表在 X 上的文章，作者 Lauren Tan。[原文链接](https://x.com/poteto/status/2123159537016533493)

![原文封面，用 Grok Bot 自动化任何事](https://pbs.twimg.com/media/G7dBzW2WwAA6sG8?format=jpg&name=900x900)

我觉得很多人没有把 Grok Bot 用到它应有的程度，因为“知道怎么自动化”本身就是一门很少有人教的技能。我写这篇文章，就是要把我用 Grok Bot 自动化任何事的方法拆开讲给你听。

## 引言

自动化出乎意料地难做好，即使是对每天都做自动化的人而言也是如此。

我会分享自己在工作与个人生活中处理自动化的方法，以及 Grok Bot 如何帮助你承担更具雄心的目标。重点不是工具本身，而是做自动化的方法。

## 自动化是一种思维方式

自动化本质上是一种任何人都能学会的思维方式：系统化、合乎逻辑地思考，把事情拆成小步骤，同时牢记目标。

自动化只有两个组成部分：一个目标（goal）和一个流程（process）。

拿日常例子来说。烤苹果派就是一个目标：你按食谱，也就是流程，一步一步做——购买并准备合适的食材、组装并装饰派、烘烤、放凉，等等。换轮胎同样是一个目标：你可能需要想办法把车顶起来以便够到轮胎，找到工具拆下旧轮胎、换上新轮胎，再把一切装回去。

简言之：目标是你最终想要的东西，流程是你到达那里的方法。

![原文插图，食谱是流程，烤好的苹果派是目标](https://pbs.twimg.com/media/G7dBzXZW8AA4e8h?format=jpg&name=900x900)

自动化和上面这两个例子是一回事：目标加流程，再加一台替你执行工作的机器、软件或机器人。机器应该遵循流程来达成目标。

这正是自动化难的原因：你必须把流程的每一步想得足够清楚，让机器人能可靠地执行；同时还要想清楚，如果事情不按计划发展会怎样、如何发现问题、怎么处理，才能确保目标仍然达成。

好消息是，这会越练越容易。走过一遍流程之后，你会开始用不同的方式思考：开始发现低效之处，开始把自己无意识在做的事自动化，在问题发生之前就识别可能出错的地方，也开始更系统地思考。

这一节最重要的一点是：重点从来不是造一个完全按你要求办事的工具，而是造一个让生活变得更好、帮助你达成目标的工具。

## Grok Bot 让自动化属于每个人

就在一两年前，自动化还只属于懂得如何搭建自动化的人，比如用 Zapier、Make.com、API 调用、脚本。那时你需要理解计算机程序如何运作、如何写代码、不同系统如何衔接，所以只有少数人能做自动化。

现在 Grok Bot 不一样了：用 Grok Bot 开始自动化任务，不需要会写代码。你可以用日常语言描述你想要什么，Grok Bot 会自行想办法替你完成。

如果你不是技术人员，我想请你暂时放下怀疑：只要把目标和流程描述得足够清楚，并给机器人完成工作所需的工具，机器人真的可以做你要求它做的任何事。它们可以使用网络、做研究、发送电子邮件和消息、创建文档、填写表格、预约，等等。

如今工作与生活越来越依赖技术，能自动化的事情也越来越多。所以值得花时间学习如何思考自动化、如何向机器人清楚地描述它。一旦习惯了，你会到处看到自动化的机会。

## 从目标开始

为了讲得具体，我们一起新建一个机器人来自动化一件事情：打开 Grok Bot，新建一个机器人，给它起个名字。想不出名字？先叫它 Potato（土豆），以后再让它给自己改名。

在开始和机器人聊天之前，我要强调：我思考自动化时，总是先想目标——最终想要什么。

常见错误是把流程误认为目标。比如你可能每天都在执行某个流程，并以为那就是要自动化的东西，但真正的目标更大。目标可能是为企业争取更多客户，而不只是给他们发一封电子邮件；目标可能是把预约订下来，而不只是在网站上填一张表。

要改成思考最终目标：这个流程是用来做什么的？它在更大的图景中处于什么位置？先把目标讲清楚，是最好的起点，因为这样你和 Grok Bot 都聚焦于最终结果，机器人也有自由去找出最好的做法。

目标确定后，先向新机器人描述目标，再请它根据目标为自己选一个名字和一张图片。直接复制下面这段发给它就行：

```text
Hi Potato, this is the goal I want you to be responsible for: <goal>. Pick out a name and picture for yourself based on it.
```

中文意思是：“土豆你好，这是我想让你负责的目标：<目标>。请根据它给自己选个名字和一张图片。”把 `<goal>` 换成你的真实目标，把 Potato 换成你给机器人起的名字。

如果你一时想不出好的入门目标，可以直接告诉机器人下面这些：

- “Save money towards buying a new car, house, college fund for my kids”（为买新车、买房、给孩子攒大学基金存钱）
- “Schedule new customer bookings for my small business”（为我的小生意安排新客户预约）
- “Improve my customer experience for my small business so they leave me good reviews”（改善我的小生意客户体验，让他们留下好评）
- “Hire new employee for my small business”（为我的小生意招新员工）
- “Gather feedback for my product so I can make improvements to it”（收集产品反馈，以便改进它）
- “Prepare slides for a weekly meeting”（准备每周例会的幻灯片）
- “Build new features for my product”（为我的产品开发新功能）

如果你不确定怎么描述目标，可以请 Potato 帮忙，让它反过来采访你：

```text
Hi Potato, I'd like you to be responsible for a goal, but I'm not sure how to best describe it. Can you ask me some questions and interview me until we have a goal that I'm happy with?
```

中文意思是：“土豆你好，我想让你负责一个目标，但我不确定怎么描述它最好。你能提些问题、采访我，直到我们得到一个我满意的目标吗？”

## 告诉它流程

告诉机器人目标之后，接下来要想：如果由你自己来达成这个目标，你会怎么做，然后把这个做法描述给机器人。

我认为，向机器人提供这些信息的最好方式，是在 Grok Bot 里使用语音听写，讲一段时间：用自己的话描述你通常的做法。不要担心说得乱，也不要先整理思路，只管把脑子里关于这件事的全部内容倒出来。

要告诉机器人的有 6 件事：

- “The steps you usually take”（你通常走的步骤）
- “The things you watch out for and pay attention to”（你留心和注意的事）
- “The apps and tools you use to do it”（你用来做这件事的应用和工具）
- “How you check that the work was done right”（你怎么检查工作做对了）
- “Where you get the information you need to do it (eg email, Slack/Teams, a ticket, an app or website)”（你做这件事需要的信息从哪来，比如邮件、Slack/Teams、工单、某个应用或网站）
- “Where you get feedback on how it went (eg customer feedback/review, feedback from colleagues)”（事情做得怎么样的反馈从哪来，比如客户反馈/评价、同事的反馈）

把流程交过去时，先让它复述一遍，不要让它马上开始执行：

```text
Potato, this is how I usually do this goal myself: <process>
I want you to think about how you can take this over completely from me. Before you begin, restate what you think my goal and process is in simple English so I can give you feedback and confirm it. I don't want you to start executing on this yet, let's focus on getting the process planned first.
```

中文意思是：“土豆，这是我自己平时做这个目标的方法：<流程>。我想让你想想怎么能完全从我手里接过去。在开始之前，请用简单的英语复述你理解的目标和流程，让我能给你反馈并确认。我还不想让你开始执行，我们先把流程规划好。”把 `<process>` 换成你用语音倒出来的那一大段流程描述。

不必担心第一次就做到完美：看看机器人复述的内容，然后通过补充更多细节或删去不合理之处来纠正它。来回几轮之后，你和机器人就能就一个清晰的计划达成一致，然后再让它开始工作、接上它需要的应用和工具。

如果想更进一步，还可以请它对照目标检查流程，看它能不能找到让流程更好、更高效的方法：

```text
Review our process against my original goal, and if you see a way to make it better or more efficient, let me know.
```

中文意思是：“对照我最初的目标检查我们的流程，如果你看到能让它更好、更高效的办法，请告诉我。”

## 教它你的思考方式

解释流程时容易忽略的一点是：很多事你做起来几乎不用思考。当你反复做同一件事时，会在不自觉中做出许多小决定。

要告诉机器人你从哪里获取信息、如何检查工作是否做对。比如要自动化处理客户提问，你会先查看客户的电子邮件了解背景，再回复。

不必一开始就解释所有可能的情况。先从几个真实例子入手，包括那些出了问题的例子，让机器人就这些例子向你提问。

直接复制下面这段发给它：

```text
Potato, help me figure out what I haven't told you about this process yet. Ask me questions about how I make decisions, where I get my information, how I check the work, and when you should ask me for help. Ask one question at a time, then walk me through a few examples so I can give you feedback before we automate this.
```

中文意思是：“土豆，帮我弄清楚这个流程里我还有哪些没告诉你的事。问我怎么做决定、信息从哪来、怎么检查工作、什么时候该来问我。一次问一个问题，然后带我走几个例子，让我在自动化之前能给你反馈。”

这样做能帮助机器人理解你的实际做法，以及它还不理解的地方，以便在自动化之前填补这些空白。

举个预约的例子：你大概知道哪些服务耗时更长、谁能做哪类工作、两次预约之间要留多少缓冲时间。这些判断对你来说可能显而易见，但机器人也需要这些背景。请想想你自己动手时**在注意什么**，以及**在什么情况下你会换种做法**。

还要告诉它信息来源和验收标准。比如：如果邮件里的时间和预约系统里的时间对不上，你信哪一个？邮件发出去了，不代表预约就订好了：预约必须正确存进系统，客户也必须收到确认。如果还在等对方补齐信息，就让机器人一直盯着这件事，之后再接着处理，而且**不要重复建一个预约**。

## 让机器人自我改进

机器人开始执行流程后，重要的是给它反馈，让它能够改进。最好的办法，是让它获得关于流程执行情况的数据。

比如机器人负责管理新客户预约，让它自我改进的一种方式，是查看客户在获得接待之前等了多久。某位客户可能在 Yelp 上说，他们等了很久才有人接待他们。如果机器人知道这一点，就能想办法改进流程。

从这个意义上说，企业越数字化，对机器人和自动化越有利。数据的可得性让机器人能够做出更好的决策。

作者建议记录 4 个时间点：

- “when they got to your shop”（客户到店的时间）
- “when they were able to speak to a service rep”（客户能和客服人员说话的时间）
- “when you took possession of their keys”（你拿到他们车钥匙的时间）
- “when service started and finished”（服务开始和结束的时间）

有了这些时间记录，就可以算出客户等了多久，更好地诊断原因。作者说这只是一个简单的例子，但同样的思路可用于任何工作流程。

机器人还可以利用某种唯一标识（ID），跨多个来源对照数据。ID 可以是客户 ID、邮箱、订单号、零件号、条形码、员工编号等等。如果你在多个应用和工具里使用 ID，要让它们既唯一又一致，这样数据才能拼到一起，机器人才能完整理解发生了什么。

最有意思的是，Grok Bot 还能**替你搭建收集数据的工具**。比如你开汽车修理店，可以让它给你做一个电脑和手机都能用的小应用，记录每次客户到店的细节。数据越多，Grok Bot 能帮你、帮你的生意、帮你的工作的就越多。

## 让机器人自动工作

接下来要解决的问题是：机器人应该在什么时候做这项工作？是在电子邮件到达时、系统里的某样东西发生变化时，还是只有在你告诉它时才开始？

没有 routine（例行程序）时，机器人只会在你要求时才工作。刚开始这样没问题，因为你可以检查工作并给出反馈，但最终你会希望它能自行启动。

通常，工作由某种触发条件引发，比如一封电子邮件或一条 Slack/Teams 消息；也可能是按固定时间定时运行，或在系统中的数据发生变化时触发。触发条件就是关键所在：如果没有触发条件，机器人就不会自行开始工作。

在 Grok Bot 里，这就是用 routine 来设置的。你直接请机器人帮你设置就行。没有 routine，你就是瓶颈；有了 routine，工作会在该来的时候自己启动。

## 安装 Dr Eggbot

我把自己关于自动化工作的全部知识都教给了 Dr Eggbot。如果你想开始自动化自己的工作，请安装 Dr Eggbot，告诉它你的目标和流程，它会帮助你入门。

安装链接：[Dr Eggbot](https://x.ai/bot/rJW52lmFLtCvy2tSHcIag)

谢谢阅读！
