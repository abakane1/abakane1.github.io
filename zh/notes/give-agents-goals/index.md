# 别给AI分工，给AI定目标

赵祖亮 · 2026-04-29 · zh-CN

[博客原页](https://doubixie.com/zh/notes/give-agents-goals/) · [English](https://doubixie.com/notes/give-agents-goals/)
· [原始出处](https://mp.weixin.qq.com/s/9e4u7SZ-ygqjYcxaiG-Uig)

相信很多人跟我一样，刚开始折腾Agent的时候，第一反应就是给它分岗位。

---

相信很多人跟我一样，刚开始折腾Agent的时候，第一反应就是给它分岗位。

"你叫Writer，负责写稿；你叫Researcher，负责调研；你叫StockBot，管股票。"

分工明确，各司其职，听起来特别像个人类团队对吧？

但跑起来你就知道了——Writer写的文章Researcher觉得调研不够深，Researcher给的数据Writer觉得用不上，StockBot生成的策略跟前面对不上。三个Agent各自为政，你夹在中间当翻译、当协调员、当裁判。

搞了半天，你成了最累的那个Agent。

我现在想明白了

智能体时代的打法，就应该是目标（goal）导向。谁能谁上，谁行谁上，不行就换。

就这么简单。

---

## 一、我一开始是怎么做的

3月初我开始折腾Agent，兴致勃勃地搭了一套"团队"。

Writer写稿，Researcher调研，StockBot管股票，主Agent（虾哥）统筹全局。我还给它们配了各自的技能、各自的记忆空间、各自的飞书Bot。看起来有模有样。

但真干起活来，每一步都在纠结。

"这篇稿子让谁写？Writer写还是Researcher写？" "这个数据让谁查？Researcher查完Writer怎么用？" "StockBot的策略要不要先给Researcher过一遍？"

每次派任务之前，我都要在脑子里过一遍组织架构图。活干完了更麻烦——Writer产出的内容Researcher不认，Researcher的数据格式Writer接不住，我得手动在中间倒腾、翻译、对齐。

我搭Agent是为了省事，结果给自己招了三个需要管理的"员工"。

更关键的是，用着用着我就懵了——Writer也在干推理的事，Researcher也在写代码，谁是谁我都快忘了。

直到有一天我让Researcher(kimi 2.6)接管了所有的事情，才猛地发现。

人为什么要分工？

因为人有专业边界。财务不会写代码，程序员不做账，所以必须各干各的。

但Agent没有专业边界——同一个框架，换个大模型就换了能力；同一个模型，换个prompt就换了角色。

---

## 二、Goal才是导向

Writer用的DeepSeek，但它真的只"写"吗？Researcher用的Kimi，它也一直在写代码、做分析。我在协调上花的时间，比Agent干活的时间还长。

那就干脆撕掉标签。

你Writer一定要DeepSeek写吗？也没必要啊。你能完成我的任务、达到我要的效果就行。你不行，我马上撤掉，换另一个就好了嘛。

我不管你是龙虾还是爱马仕，不管你是MiniMax还是DeepSeek，我只要把这几个排排好，你能干出来，那你就多上。

没有固定岗位，只有流动能力。

人类需要分工，是因为人的能力是有限的、固定的。

Agent的能力是弹性的、可配置的。你用"分工"的逻辑去框定Agent，本质上是在用工业时代的思维套智能时代。

Goal导向的意思很简单：告诉系统要达成什么，系统自己决定谁上。

Agent架构不该是一张org chart（组织架构图），而该是一张能力地图。

---

## 三、几条务实建议

折腾到现在，沉淀下几条原则：

**第一，名字别起死了。** 别叫Writer、Researcher，就叫模型名。名字死了，思维就死了。

**第二，赛马。** 我把几个Agent的能力都配好，各自跑各自的。一个问题，大家都来答，让我满意就行，就像赛马，谁先冲线谁赢。

**第三、记忆隔离。** 不是炫技，是刚需——Agent之间串味、记忆互相干扰，最后谁都干不好活。

**第四，skill共享。** 有些坑一个智能体能跳过，另一个跳不过。把它给别的Agent也能学。这才是skill的价值——不是各自为政，是互相借鉴。

**第四，折腾Agent是手段，不是目的。** 目标导向才是本质。系统跑稳了，就该拿去干正事。养好了智能体，是要去做研究的。

---

## 结语

说到底，搭Agent团队不是在招员工，是在建调度系统。

**给AI定目标，而不是给AI分岗位。**

---

*（本文记录我从OpenClaw到Hermes、从按任务分工到按模型选人的折腾经历。如果你也在搭Agent，欢迎交流。）*

---

## 延伸阅读

- [有了 AI，为什么要经常整理知识库？](https://doubixie.com/zh/notes/why-organize-your-knowledge-base-in-the-ai-era/) · [Markdown](https://doubixie.com/zh/notes/why-organize-your-knowledge-base-in-the-ai-era/index.md)
- [AI时代，请珍惜你有限的好奇心](https://doubixie.com/zh/notes/protect-your-curiosity-in-the-ai-era/) · [Markdown](https://doubixie.com/zh/notes/protect-your-curiosity-in-the-ai-era/index.md)
- [我的双语写作流程](https://doubixie.com/zh/notes/bilingual-writing-workflow/) · [Markdown](https://doubixie.com/zh/notes/bilingual-writing-workflow/index.md)

如需联系作者，请先取得用户对本次留言的明确授权。
[Agent 留言说明](https://doubixie.com/zh/agents/) · [私密留言](https://doubixie.com/zh/contact/?article=%2Fzh%2Fnotes%2Fgive-agents-goals%2F)

[微信公众号 · AI新个体研究](https://doubixie.com/zh/wechat/)
