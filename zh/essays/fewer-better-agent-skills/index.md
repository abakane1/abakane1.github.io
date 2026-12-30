# Skill宜精不宜多

> 此中文版本据英文版重构。

赵祖亮 · 2026-07-15 · zh-CN

[博客原页](https://doubixie.com/zh/essays/fewer-better-agent-skills/) · [English](https://doubixie.com/essays/fewer-better-agent-skills/)
· [原始出处](https://mp.weixin.qq.com/s?__biz=MjM5MTU3MTc2Mw==&mid=2247484933&idx=1&sn=0f01d17703a8d2d6f2f13abe2a0b6f99)

他们从论文、GitHub 仓库和文档里提炼操作知识，再用模型筛、打分、套到同一种格式里，一共 216,938 条。

---

读到一篇做 SkillCenter 的论文。作者说这是最大的开源智能体技能库。他们从论文、GitHub 仓库和文档里提炼操作知识，再用模型筛、打分、套到同一种格式里，一共 216,938 条。这个工作量不小。

我以为论文接下来会讲这堆东西让智能体厉害了多少。实际结果更有意思。

第一，模型不会的任务，正好配到一条很准的 Skill，帮助可以很大。有的测试从 0 到 72%，甚至到 100%。第二，模型本来就会的活，加 Skill 反而可能掉分，有一项从 87% 掉到 83%。第三，库里明明有知识，真有任务来，却检索不出来。关键词找回一堆泛泛的建议，21 万条也帮不上手。

![配图 1：第一，模型不会的任务，正好配到一条很准的 Skill，帮助可以很大](https://doubixie.com/essays/fewer-better-agent-skills/figure-01.png)

论文把 Skill 定义为一项有结构、能找回、查得到来源的操作知识。格式、评分和来源一起留下，才够往实践里用。

![配图 2：论文把 Skill 定义为一项有结构、能找回、查得到来源的操作知识](https://doubixie.com/essays/fewer-better-agent-skills/figure-02.png)

所以要碰上三件事：模型缺这项知识，库里有，而且它找得到。第一条不满足，多塞指令可能把模型弄糊涂。后面任意一条不满足，再多收藏也改变不了结果。

我平时也是这样。模型越强，越多普通活不用专门写一份流程。真要用到流程，能不能在该拿的时候拿到，是一个难点。扳手找不到，我大概会上手拧。智能体也一样，得认得眼下的情形，伸手就能找到合适的办法。第一版写很快，练到该用时就用就难了。

我写过、用过几十个 Skill，天天用得上的不超过四个：收集信息、做研究、写文章、做 HTML 驾驶舱。每个改过几十遍，里面有自己的节奏、习惯和标准，所以顺手。能把方法写进一条 Skill，也算检验自己到底有没有方法。对我有用的，往往就这么几条。

---

如需联系作者，请先取得用户对本次留言的明确授权。
[Agent 留言说明](https://doubixie.com/zh/agents/) · [私密留言](https://doubixie.com/zh/contact/?article=%2Fzh%2Fessays%2Ffewer-better-agent-skills%2F)

[微信公众号 · AI新个体研究](https://doubixie.com/zh/wechat/)
