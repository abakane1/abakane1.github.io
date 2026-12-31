# 从 0 读懂 AI 自我进化（三）：我终于看懂了现代 Agent，RSI 是顺着这张图纸自然出现的下一步

赵祖亮 · 2026-09-03 · zh-CN

[博客原页](https://doubixie.com/zh/essays/ai-self-evolution-03-modern-agent-to-rsi/) · [English](https://doubixie.com/essays/ai-self-evolution-03-modern-agent-to-rsi/)
· [原始出处](https://mp.weixin.qq.com/s?__biz=MjM5MTU3MTc2Mw==&mid=2247485431&idx=1&sn=82c176dd15a2c2240a9405ac525f77df)
· [专题导读](https://doubixie.com/zh/topics/ai-self-evolution/)

后面的 Σ，论文叫 scaffold，或者 harness，包括提示词、记忆、工具，以及路由、调度、安全限制这些控制逻辑。

---

> [微信原文](https://mp.weixin.qq.com/s/jnXdLuy30y8ZAblgkPBW2Q)



前两篇，从高斯转到图灵，历史差不多了。

终于开始给现代 Agent 下定义。

现代 Agent 到底是什么

论文给出的公式很简单：

Aₜ = (θₜ, Σₜ)

前面的 θ，是基础模型的参数。后面的 Σ，论文叫 scaffold，或者 harness，包括提示词、记忆、工具，以及路由、调度、安全限制这些控制逻辑。[^1]

前面很多零散的东西突然接到了一起：为什么要把记忆单独拿出来，为什么 Agent 那么烧 Token，为什么大家开始谈 1M 上下文，以及递归自我改进（Recursive Self-Improvement，RSI）为什么偏偏在这个时候被提上议程。

总结一下：基础模型加上 harness，才是一个正在工作的 Agent。

![现代 Agent 的结构：基础模型与 harness](https://doubixie.com/essays/ai-self-evolution-03-modern-agent-to-rsi/figure-01.png)

*论文原图 Figure 5：现代 Agent 不只是一个基础模型，外面还有提示词、工具、记忆等 harness。来源：Ren 等，2026。*

我以前知道 harness 很重要，但更多把它理解成模型外面的一层工程包装。读到这里，发现这样理解并不完善。

论文说，基础模型本质上是一个无状态的推理引擎。上一轮的指令、记忆和结果，如果不重新送进来，对这一轮的模型来说，就像没有发生过。

所以，harness 不是为了让模型用起来更方便才加上去的。恰恰是因为模型无状态，想让它连续地做事，就必须在外面给它搭一套能够保存状态、调用工具、安排步骤的结构。

我换来换去的那些 Agent，真正决定它怎么工作的，不只是哪一个模型，还有它读了哪些记忆、装了哪些 skill、能用什么工具。

Agent 的"我"，至少有相当一部分住在 harness 里。

论文还特意提到，自然语言成了感知、推理和工具操作的统一接口。这又接回了第一篇留下的问题：提示词、记忆、工具说明和执行结果都能写成语言，同一个模型既能读任务，也开始能够读自己的工作方式。harness 自我修改的入口，就藏在这里。

● ● ●

为什么 Agent 那么烧 Token

顺着定义往下想，我明白了另一个问题。

聊天机器人一般读一次问题，回答一次。只要窗口关了，就结束了。

Agent 却要制订计划、调用工具、读取结果，再决定下一步。

这样才能一步一步做下去。

每做一次，就要把结果和背景都读进入上下文。

它做得越久，临时状态越长；步骤越多，被反复送进模型的内容也越多。

token 消化当然会长得很快。

以前我把 Token 理解成使用 Agent 的成本。现在看，它也是 Agent 维持工作状态的材料。

模型参数里的知识，训练一次可以反复调用。harness 里的记忆每次要"想起来"，却得重新搬进上下文。所以记忆系统不只要记得准，还要决定每次究竟搬多少东西。

● ● ●

1M 上下文，不只是更长的聊天框

这样再看 1M 上下文，我的理解也变了。

它当然可以一次塞进更多文档。但对 Agent 来说，更重要的是，它能装下完整的任务轨迹：最初的目标、走过的步骤、工具返回的材料、犯过的错误，以及后来修改的计划。

1M 上下文不只是一个更大的聊天框，而是这一轮 Agent 爆发的基础。

没有这么大的临时工作区，harness 搭得再复杂，Agent 也跑不远。

但仔细想想，这样还不完善。

论文在公式后面又加了一层，叫临时执行状态 Xₜ。KV cache、中间计划、短期工作记忆，都在这里。

它们当然会让 Agent 在当前任务里表现得越来越懂情况，甚至像是学会了什么。可任务结束，窗口被清掉，这些变化也就消失了。

论文把这叫适应，还没有叫自我改进。

这个分界蛮有意思。关键不在于它当场有没有变聪明，而在于这次变化能不能跨过任务边界，留到下一次。

● ● ●

从上下文到自学习，差一次写回

接下来，论文终于开始定义"自我改进"。

Agent 在执行中会产生成功和失败的轨迹、对结果的批评、验证器给出的结论，以及下一次应该怎样修改的建议。上下文足够长，它就能看见这些材料，也能当场调整。

但这还不够。

还要有一个更新机制，把其中有用的部分写回去。要么更新基础模型的参数 θ，让下一版模型发生变化；要么更新 harness 的 Σ，修改提示词、记忆、工具和工作流程，让下一次执行直接换一种做法。

前一种更慢，更像自己出教材，下一版再拿去上课。后一种更快，不改脑子，先改自己的操作手册。

我现在用的记忆和 skill，其实已经站在后一条路上。区别只是，今天很多修改还是人帮 Agent 做的。要叫"自我改进"，还得继续追问：这些材料是不是它自己执行产生的，修改是不是由它自己的回路提交的。

而且，这两条路很自然地会接在一起。Agent 在真实工作里积累的轨迹，不只可以拿去修改 harness。做得好的、做失败的、后来怎样改对的，也可以成为下一轮训练模型的样本。

![自我改进的两条路：更新模型与更新 harness](https://doubixie.com/essays/ai-self-evolution-03-modern-agent-to-rsi/figure-02.png)

*论文原图 Figure 1：左边更新基础模型参数，右边更新提示词、工具、记忆或整套 harness。来源：Ren 等，2026。*

强化学习很难的一件事，就是奖励函数怎么定。可 Agent 已经在完成现实任务了：代码有没有通过测试，工具有没有执行成功，文件有没有生成，用户最后采用还是退回，这些不就是现成的反馈吗？

当然，很多现实工作没有唯一答案，Agent 也可能钻评价规则的空子。但至少，奖励信号不必完全从实验室里凭空设计。真实工作本身就在生产轨迹、结果和反馈。

到这里，我才真正看懂，这篇综述为什么一直强调"持久"和"内生"。

一段更长的上下文，可以产生更完整的经验；一个更新回路，才有可能把经验留下来。

● ● ●

顺着做下去，RSI 就出现了

这样回头看，RSI 并不是突然多出来的一步。

现代 Agent 本来就在做现实工作。成功和失败的经验留下来，可以先改 harness；积累多了，又可以成为训练样本，去改下一版模型。

下一版 Agent 再去做更多工作，生产新的经验和反馈。如果它还能够用这些反馈，改进自己下一轮"怎样改进"，递归就开始了。

所以 1M 上下文和 Token 很重要。任务跑得足够长，才会产生完整的现实轨迹；轨迹留下来，才谈得上修改 harness 或者训练模型。

这当然还不能证明 RSI 已经发生。反馈准不准，改进能不能迁移，错了以后怎么退回来，仍然都是问题。

但读完定义这一节，我大概明白了，为什么这件事偏偏在现在被重新提上议程。它不是等所有零件忽然凑齐以后才开始，而是现代 Agent 按照现在的方式继续往前走，自然会碰到的问题。

RSI 是顺着这张图纸自然出现的下一步。

## 参考来源

[^1]: Zhe Ren 等：《Self-Improvements in Modern Agentic Systems: A Survey》，§3.1—§3.2，arXiv，2026-07-14。[arXiv 原文](https://arxiv.org/abs/2607.13104)

---

---

## 延伸阅读

- [从 0 读懂 AI 自我进化（四）：数据是怎么飞轮起来的](https://doubixie.com/zh/essays/ai-self-evolution-04-data-flywheel/) · [Markdown](https://doubixie.com/zh/essays/ai-self-evolution-04-data-flywheel/index.md)
- [从 0 读懂 AI 自我进化（二）：图灵为什么要造一台“儿童机”（Child Machine）](https://doubixie.com/zh/essays/ai-self-evolution-02-turing-child-machine/) · [Markdown](https://doubixie.com/zh/essays/ai-self-evolution-02-turing-child-machine/index.md)
- [AI时代，请珍惜你有限的好奇心](https://doubixie.com/zh/notes/protect-your-curiosity-in-the-ai-era/) · [Markdown](https://doubixie.com/zh/notes/protect-your-curiosity-in-the-ai-era/index.md)

[订阅本专题 · RSS](https://doubixie.com/zh/topics/ai-self-evolution/rss.xml)

如需联系作者，请先取得用户对本次留言的明确授权。
[Agent 留言说明](https://doubixie.com/zh/agents/) · [私密留言](https://doubixie.com/zh/contact/?article=%2Fzh%2Fessays%2Fai-self-evolution-03-modern-agent-to-rsi%2F)

[微信公众号 · AI新个体研究](https://doubixie.com/zh/wechat/)
