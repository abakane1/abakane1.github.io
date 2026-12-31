# GPT-5.6 开始参与造下一代模型：RSI 不再只是一个赌注

赵祖亮 · 2026-08-02 · zh-CN

[博客原页](https://doubixie.com/zh/essays/gpt-5-6-and-recursive-self-improvement/) · [English](https://doubixie.com/essays/gpt-5-6-and-recursive-self-improvement/)
· [原始出处](https://mp.weixin.qq.com/s/dOyrnNbT93XiPuQizJFLIw)

翁荔在两天内，做了两个看起来有些矛盾的决定。

---

翁荔在两天内，做了两个看起来有些矛盾的决定。

如果你对这个名字不熟悉，我先简单介绍一下。

翁荔，英文名 Lilian Weng，OpenAI 前研究与安全副总裁，做过机器人、应用研究和安全系统。她长期维护的技术博客 Lil'Log，写过智能体、幻觉、奖励作弊等大模型领域的关键问题，不少 AI 从业者都把它当参考资料。

![原文引用的翁荔公开个人资料](https://doubixie.com/essays/gpt-5-6-and-recursive-self-improvement/figure-02.png)

离开 OpenAI 后，她参与创办了 Thinking Machines Lab。这家公司由 OpenAI 前 CTO Mira Murati 发起，聚集了一批原 OpenAI 核心研究人员。

所以，翁荔接下来去哪里，不只是一条普通的人事新闻。

她先以健康为由离开 Thinking Machines Lab，希望以后承担更窄、更可预期的职责。两天后，OpenAI 确认她回归，带领一支高级研究团队，支持各研究团队的 RSI 工作。

![配图 2：离开 OpenAI 后，她参与创办了 Thinking Machines Lab](https://doubixie.com/essays/gpt-5-6-and-recursive-self-improvement/figure-03.png)

有人调侃，翁荔的"病"这么快就好了。

我觉得这种解释太省事。

做一家创业公司的联合创始人，和聚焦一个研究方向，是两种完全不同的负担。她不是去了一个更清闲的地方，而是把责任重新收窄到一个具体问题上：

能不能让今天的模型，参与造出明天更强的模型。

这就是 RSI，Recursive Self-Improvement，递归自我改进。

![配图 3：做一家创业公司的联合创始人，和聚焦一个研究方向，是两种完全不同的负担](https://doubixie.com/essays/gpt-5-6-and-recursive-self-improvement/figure-04.jpg)

● ● ●

## 01 今天的 RSI，到底走到了哪一步

一提到递归自我改进，很多人想到的是：模型修改自己的权重，重新训练、评估，再部署出更强的下一代。人类站在旁边，AI 自己一轮轮升级。

这是终局想象。

现实中的 RSI，是从更小的环节开始的。

1. 先是模型改进自己的工作方式，比如调整提示词、上下文和工具调用，甚至修改包围模型的那套 Harness。

2. 再往前一步，它开始进入 AI 研究流程：排查研究系统的故障，优化 GPU Kernel 和训练方案，运行实验、分析结果，参与改进另一个模型。

3. 最后才是完整闭环——从提出研究方向到训练、评估和部署，主要由模型自己完成。

OpenAI 目前公开确认的，是前两步，还不是最后一步。他开始降价了，是因为模型自我改进了。

这个边界要说清楚。说 GPT-5.6 已经能自主造出下一代 GPT，是夸大；但说 RSI 仍然只是科幻，也不符合已经发生的事情。

● ● ●

## 02 比"自己改代码"更重要的，是 OpenAI 开始给 RSI 打分

GPT-5.6 发布时，OpenAI 披露了一组内部数据。

在测试阶段，活跃研究员使用 GPT-5.6 产生的日均输出 Token，超过了 GPT-5.5 最高水平的两倍。过去六个月，用于内部编程推理的研究算力增长了 100 倍，智能体 Token 使用量增长了约 22 倍。

使用量增加，只能说明研究员越来越依赖它，还不能证明研究真的做得更好了。

所以 OpenAI 又建立了一套内部评估，测试 GPT-5.6 能否调试研究系统、优化 Kernel 和训练方案、运行机器学习实验，以及改进另一个模型。

这套评估就叫 **RSI Index**。

GPT-5.6 Sol 的综合得分比 GPT-5.5 高了 16.2 分。

我觉得最值得注意的，不是 16.2 这个数字，而是 OpenAI 已经开始用"RSI"给内部研究能力命名、拆任务、做评估。

![Artificial Analysis 比较模型能力与使用成本的图表](https://doubixie.com/essays/gpt-5-6-and-recursive-self-improvement/figure-05.png)

演示可以挑一个成功案例，评估却要反复运行。当一家公司开始认真给一件事打分，通常意味着它准备管理这件事，并把它变成日常流程。

● ● ●

## 03 为什么一批聪明人重新回到技术一线

把这个背景放回去看，翁荔的选择就容易理解了。

Karpathy 放下自己的 AI 教育创业项目，加入 Anthropic 的预训练团队；Workday 前 CTO Peter Bailis、You.com 联合创始人兼 CTO Bryan McCann，也都以 MTS 的身份进入 Anthropic。

MTS 是 Member of Technical Staff，基础模型公司里常见的技术职位。它听起来不如 CTO 显眼，但并不等于普通工程师，更不一定是职位倒退。

这些人的具体方向不同，不能简单说他们都在做 RSI。但他们都在做同一个选择：离开需要处理大量组织事务的位置，回到离模型训练和研究更近的地方。

过去，一个技术人才想扩大影响力，通常要带更多人、管更大的团队。因为人的执行能力有限，管理是放大个人能力最直接的方式。

现在，模型开始承担一部分代码、实验和分析工作。研究员的杠杆，不只来自团队规模，也来自他能不能定义一个好问题、设计一套可靠评估，再让模型批量执行。

这并不意味着管理不重要。大规模训练、产品、安全和商业化仍然需要复杂的组织协作。

只是对一部分顶尖研究者来说，最有影响力的位置未必在组织架构的最高处，而可能在模型迭代的最前线。

● ● ●

## 04 RSI 是工程方向，也是资本故事

据《华尔街日报》报道，OpenAI 已把截至 2030 年的预计算力支出提高到约 7500 亿美元。这个数字是整个算力计划，不是 RSI 的专项预算。

但这么多钱花下去，资本市场一定会追问：回报从哪里来？

如果算力只是用来训练一代又一代更昂贵的模型，它就是不断上升的成本。可如果今天的模型能帮助研究员排查问题、运行实验，缩短下一代模型的研发周期，算力就同时变成了研究效率的放大器。

这套循环是：

更多算力 → 模型参与研究 → 更快做出下一代模型 → 产品和收入增长 → 再投入更多算力。

RSI 为巨额算力投入提供了一种复利解释。

矛盾吗？不矛盾。

一个技术方向完全可以既有真实进展，又承担资本叙事。问题不在于 OpenAI 有没有讲故事，而在于这套循环能不能被验证。

目前的数据能证明两件事：GPT-5.6 更会做研究任务了，OpenAI 的研究员也更愿意使用它了。

但从"模型会帮忙"到"模型稳定缩短研发周期"，中间还隔着实验能否复现、改动能否通过安全审查，以及大量没有公开的失败案例。更不能由此直接推出，7500 亿美元一定能换来相应的商业回报。

所以，我真正关心的不是翁荔为什么换公司，而是她进入 OpenAI 以后，这套研究循环能不能真的缩短下一代模型的研发时间。

我的判断是，RSI 已经成为事实，但目前是**工程流程上的事实**，还不是 **AI 完全自治的事实**。

过去大家争的是谁先做出最强的模型。

接下来争的，可能是谁能让最强的模型，最快变成自己的研究员。

● ● ●

## 参考来源

01 OpenAI：GPT-5.6 官方发布与 RSI Index
02 Lilian Weng：Harness Engineering for Self-Improvement
03 TechCrunch：Andrej Karpathy 加入 Anthropic 预训练团队
04 OpenAI：A scorecard for the AI age
05 Blockspace 转述《华尔街日报》：OpenAI 提高截至 2030 年的预计算力支出
06 华尔街见闻：翁荔回归 OpenAI 与 RSI 人才流动
07 The Information：Workday 前 CTO Peter Bailis 加入 Anthropic 任 MTS
08 OfficeChai：多位技术高管转任 Anthropic MTS

---

---

## 延伸阅读

- [从 0 读懂 AI 自我进化（七）：AI 怎样改进自己的提示词](https://doubixie.com/zh/essays/ai-self-evolution-07-prompt-optimization/) · [Markdown](https://doubixie.com/zh/essays/ai-self-evolution-07-prompt-optimization/index.md)
- [从 0 读懂 AI 自我进化（五）：AI 怎么教会自己](https://doubixie.com/zh/essays/ai-self-evolution-05-learning-from-self-generated-feedback/) · [Markdown](https://doubixie.com/zh/essays/ai-self-evolution-05-learning-from-self-generated-feedback/index.md)
- [从 0 读懂 AI 自我进化（六）：语言为什么是自我改进的钥匙](https://doubixie.com/zh/essays/ai-self-evolution-06-language/) · [Markdown](https://doubixie.com/zh/essays/ai-self-evolution-06-language/index.md)

如需联系作者，请先取得用户对本次留言的明确授权。
[Agent 留言说明](https://doubixie.com/zh/agents/) · [私密留言](https://doubixie.com/zh/contact/?article=%2Fzh%2Fessays%2Fgpt-5-6-and-recursive-self-improvement%2F)

[微信公众号 · AI新个体研究](https://doubixie.com/zh/wechat/)
