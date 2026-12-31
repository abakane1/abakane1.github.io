# 上下文够长，AI才能真正“记住”

赵祖亮 · 2026-04-27 · zh-CN

[博客原页](https://doubixie.com/zh/notes/long-context-lets-ai-remember/) · [English](https://doubixie.com/notes/long-context-lets-ai-remember/)
· [原始出处](https://mp.weixin.qq.com/s/1lPNDjv4D3RWNu0cdgwZOQ)

如果你也是和我一样，在用龙虾（OpenClaw）、Hermes 这些智能体在做一些工作，大概率都会遇到这种情况：任务做到第七八步，AI就开始"失忆"了。不是不知道自己在干什么，就是反反复复地绕圈子。

---

## 一篇关于DeepSeek 1M上下文的实测感想

---

如果你也是和我一样，在用龙虾（OpenClaw）、Hermes 这些智能体在做一些工作，大概率都会遇到这种情况：任务做到第七八步，AI就开始"失忆"了。不是不知道自己在干什么，就是反反复复地绕圈子。

模型能力是一方面，但我觉得更多是因为，前面的操作都被"忘记"了。有句俗话叫"走得远了，忘记自己当初为什么走了"，用在现在的 Agent 上特别合适。

昨天 DeepSeek 把上下文推到了 1M，我试了一下。不敢说"从玩具变成工具"这种大话，但是实打实地——往前又走了一大步。

---

## 一、为什么说句话就占掉 30% 的窗口？

现在主流的大模型，上下文窗口在200K左右。看起来不少，但用在Agent 长流程里，往往不够用。

原因不是任务本身有多长，而是 Agent 的"隐形成本"。你以为只是输入了一句话，但系统在后台已经塞进了大量的前置条件：Prompt设定、框架定义、工具描述、API 接口说明……不知不觉中，20%到 30%的窗口就已经被吃掉了。

这还只是开始。随着任务推进，中间结果不断累积，早期信息被一点一点挤出。走到后面，AI 开始出现"断片"：上一句跟下一句完全不记得了，重复已经做过的操作，或者干脆开始瞎编。

---

## 二、1M 到底改变了什么？

最直接的理解当然是"能装更多字"。1M tokens 大约相当于一部长篇小说，或者二三十篇深度研报。

但更重要的是：模型终于能"看到全貌"了。

以前做知识库，AI 更像一个"检索员"——你提问，系统在库里匹配几段相关内容，再让模型总结。模型很多时候是在"管中窥豹"。现在你可以把整个体系的背景资料一次性全部喂给它，让它在理解全局的基础上做逻辑推理。

我自己测过：把三十多万字的研究材料打包丢进去，让它找瓶颈和矛盾点。以前分段喂，每次两三份，模型能总结每份说了什么，但串起来很难。这次不但一次性喂完，模型找出了五处关键问题，还主动关联了不同文件的交叉印证——这些关联，分段输入时从未出现过。

---

## 三、长任务的真正痛点，不是"慢"，是"偏"。

现在有很多解决长任务的方法，比如先制定详细计划，再一步一步执行。听起来合理，但问题是：每一步都做得很好，最后结果却错了。为什么？因为做到后面，AI 已经不知道自己最初要干什么了。

1M的做法我觉得是更优雅的解法——不是搞更复杂的规划框架，而是直接把上下文给够。让 AI 在整个过程中都能"记住"最初的目标和前面的所有判断，自然就不会跑偏。

---

## 四、贵，但方向是对的。

1M 上下文当然有代价：速度变慢，成本拉高。以我个人的使用习惯为例，小米家也是1M，99-100 元的会员费用，大概三四天就能用完。v4 Pro计价单位已经从分上升到角了。

但 DeepSeek 是开源的。这意味着它会把 1M 乃至更大上下文的窗口能力推向整个行业，推动价格往下走。华为昨天也说了，下半年价格会下来。

我相信，就像各类Claw一样，这条路的核心逻辑是"大力出奇迹"——给够空间，让模型自己处理复杂关系，而不是靠人设计一堆拆分策略。很期待这个方向继续推进。

---

你平时用 Agent 跑长流程的时候，有没有遇到过"做到一半突然失忆"的情况？是在什么场景下？欢迎在评论区说说。

---

## 延伸阅读

- [AI时代，请珍惜你有限的好奇心](https://doubixie.com/zh/notes/protect-your-curiosity-in-the-ai-era/) · [Markdown](https://doubixie.com/zh/notes/protect-your-curiosity-in-the-ai-era/index.md)
- [龙虾一年了](https://doubixie.com/zh/notes/one-year-of-openclaw/) · [Markdown](https://doubixie.com/zh/notes/one-year-of-openclaw/index.md)
- [第一次动了自己做智能体工作台的念头](https://doubixie.com/zh/notes/building-my-own-agent-workbench/) · [Markdown](https://doubixie.com/zh/notes/building-my-own-agent-workbench/index.md)

如需联系作者，请先取得用户对本次留言的明确授权。
[Agent 留言说明](https://doubixie.com/zh/agents/) · [私密留言](https://doubixie.com/zh/contact/?article=%2Fzh%2Fnotes%2Flong-context-lets-ai-remember%2F)

[微信公众号 · AI新个体研究](https://doubixie.com/zh/wechat/)
