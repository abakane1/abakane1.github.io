# 人人都在谈“世界模型”，但他们谈的不是同一个世界

赵祖亮 · 2026-08-16 · zh-CN

[博客原页](https://doubixie.com/zh/essays/which-world-does-your-world-model-model/) · [English](https://doubixie.com/essays/which-world-does-your-world-model-model/)
· [原始出处](https://mp.weixin.qq.com/s/Ti3qq0xsh7NtcYg_GSJYWQ)

8 月 11 日，王坚主任第二次来我们院交流。

---

8 月 11 日，王坚主任第二次来我们院交流。之江实验室主任王坚来我院做专题讲座。

感谢院里，给了宝贵的向大拿提问机会。很努力的举手，抢到了问的机会。

我的问题：您怎么看世界模型？

两年前他第一次来时，我问的也是这个。

他的回答也基本一致，我总结了一下，就一句：

**做出来，才叫世界模型。**

不意外，但更期待。

过去两年，“世界模型”已经热得不能再热。Sora、自动驾驶、机器人、空间智能，几乎谁都在讲。论文、产品、融资，也没停过。

问题不是这两年没进展，是“世界模型”这个词，跑得比东西快。

● ● ●

## 01 大家说的，根本不是同一个“世界”

先看 Sora。

OpenAI 讲的，是视频模型能不能变成“世界模拟器”。给它一句话。它就生成一段有空间、有时间、看上去还能继续发展的画面。这里的世界，首先是一个能被生成出来的视觉世界。[1]

![Sora 生成画面](https://doubixie.com/essays/which-world-does-your-world-model-model/figure-01.jpg)

*Sora 生成画面。画得像世界，不等于掌握了世界的规律。来源：OpenAI。*

LeCun 讲的不是这个。

画面像，算理解世界吗？他追问的是这件事。

他一直不太认可逐像素预测这条路，认为模型应该学习更抽象的状态变化。Meta 后来做出 V-JEPA 2，不只看视频，也开始让机器人根据模型的预测去抓取、移动物体。[2]

李飞飞的 World Labs 又是另一回事。

它的产品 Marble，可以把文字、图片和视频变成一个能走进去、能编辑的 3D 场景。它首先解决的是空间问题：怎样让 AI 生成一个可以进入的世界。[3]

![Marble 三维场景](https://doubixie.com/essays/which-world-does-your-world-model-model/figure-02.png)

*Marble 生成的可探索三维场景。来源：World Labs。*

王坚主任没有用到“世界模型”。

他关心的是科学数据。不是让模型读人写出来的论文，再复述人类已经知道的东西，而是直接面对观测数据，找出自然世界里的规律，而且这些规律最后要能验证。[4]

斗胆总结一下，其实都还是讲世界模型。

一个在生成画面，一个在预测变化，一个在建空间，一个在找规律。

你把它们放在一张图里，就知道这个词为什么越来越乱了。

哪一个才是真的？这个问法本身可能就错了。

*同一个词，背后其实是四个不同的问题。*

这几条路线不能简单说谁真、谁假。

更准确的说法是：它们可能，都在不同路上，去抓住世界的一部分。

● ● ●

## 02 我原来想给“世界模型”画一条线

我最早看这批材料时，想法很直接。

干脆定一个标准：能表示世界，能预测下一步，还能推演“如果我这么做，会发生什么”。三样齐了。才叫世界模型。

这个说法听起来很顺。

真有这么清楚吗？

但再往下查，不能写这么满。

原因是，世界模型从来没有一个所有人都认的边界。2026 年刚出来的一篇定义和路线图论文，开头就在讲这件事：从强化学习到视频生成，再到机器人，大家都在用这个词，但对它应该预测什么、怎么建，没有共识。[5]

而且技术也在往前走。

如果还把 JEPA 写成“只有表征和预测，没有行动”，已经不准确了。V-JEPA 2 用 62 小时机器人数据做第二阶段训练，已经能在没见过的环境里做抓取和放置。Meta 公布的新物体抓放成功率是 65%—80%。[2]

*V-JEPA 2 机器人实验。模型开始从“看世界”走向“试着在世界里做事”。来源：Meta AI。*

当然，这离“理解整个物理世界”还很远。

远得很。

它证明的是：在有限任务里，模型已经可以拿预测去做规划。

这算不算行动？当然算。

不能因为它还不通用，就说行动这格完全是空的。

Sora 也一样。

OpenAI 原文并没有宣布“Sora 就是世界模拟器”。它说得更克制：继续扩展视频模型，可能是通往世界模拟器的一条路。

所以我现在不太想争“谁有资格使用世界模型这个名字”。

我更愿意问几个笨问题：

它到底看见了什么？

它能预判什么？

如果加入一个动作，它能不能算出后果？

最后，算出来的东西，现实认不认？

● ● ●

## 03 这也是我为什么一直盯着智能驾驶

我一直很关注这个问题，不是突然对一个新名词感兴趣。

我是从智能驾驶这条线追过来的。

车开上真实道路以后，很多概念就没法糊弄了。

它得知道旁边有什么，得猜行人和其他车辆下一步往哪走，还得判断：我现在加速、刹车或者变道，局面会变成什么样。

判断对不对，几秒钟后就有答案。

甚至更快。

在实验室里，一段视频偶尔长出一只手、少掉一个杯子，大家还能把它当生成瑕疵。

放到路上？不行。

这就是我觉得智能驾驶有意思的地方。它把感知、预测、行动和验证，全压进了同一个场景。

但这里也要收一下。

一辆车把道路环境学得再好，做出来的首先也是一个“驾驶世界模型”，不等于它理解了整个世界。

能在一个具体世界里跑通，已经很难了。

没必要急着把“整个世界”背到身上。

● ● ●

## 04 要做出来

别先告诉我你叫什么。

告诉我，你做出来的东西能不能工作，能不能被验证。

说白了——名字可以争，结果很难争。

这个要求其实很老。

也很硬。

1943 年，Kenneth Craik 提出，人脑会建立一个关于外部现实的“小模型”，用来提前试一试不同选择。[6]

2018 年那篇《World Models》，也是让智能体先学习环境，再到自己生成的“梦境”里训练，最后把策略带回真实环境。[7]

![World Models 2018 原理图](https://doubixie.com/essays/which-world-does-your-world-model-model/figure-03.png)

![V-JEPA 2 的机器人操作实验](https://doubixie.com/essays/which-world-does-your-world-model-model/figure-04.jpg)

*2018 年《World Models》的做法：先在模型生成的“梦境”里训练，再回到真实环境。*

![2018 年 World Models 让智能体在生成环境中训练](https://doubixie.com/essays/which-world-does-your-world-model-model/figure-05.png)

这条线一直没有离开过行动和检验。

只是 Sora 把“世界模型”带出强化学习圈以后，这个词突然变大了。视频、3D、机器人、自动驾驶、科学计算，全装了进来。

装得越多，听起来越像下一代 AI 的总路线。

也就越难验证。

所以“做出来才算”不是一句保守的废话。

它其实是在给这个越来越大的词减压。

● ● ●

## 05 写在最后：为什么现在谁都需要“世界模型”

写到这里，很容易把这件事全归到营销上。

我原来甚至想写，“世界模型是 AGI 叙事的承重墙”。

这句话有一半对，但也不能写得太满。

技术需求是真的。

现在的大语言模型，学得再好，主要还是在人类留下的文字、图片和代码里打转。想让 AI 进入汽车、机器人和实验室，它就必须知道外部环境怎么变化，也要知道自己的动作会带来什么后果。

这不是讲故事能解决的。

但另一半也是真的。

矛盾吗？不矛盾。

一旦承认只把语言模型继续做大，未必能直接走到物理世界，产业就需要一个新方向来承接下一轮投入。

“世界模型”刚好足够大。

刚好合适。

机器人可以装进去，自动驾驶可以装进去，空间智能和科学智能也可以装进去。

它既是一条技术路线，也是一只很大的口袋。

以后再听到一家公司说自己在做世界模型，我大概不会先问它用了什么架构。

我会先问：

**你做的，到底是哪一个世界？**

---

## 参考资料

[1] OpenAI：《[Video generation models as world simulators](https://openai.com/index/video-generation-models-as-world-simulators/)》。

[2] Meta AI：《[Introducing the V-JEPA 2 world model and new benchmarks for physical reasoning](https://ai.meta.com/blog/v-jepa-2-world-model-benchmarks/)》。

[3] World Labs：《[Marble: A Multimodal World Model](https://www.worldlabs.ai/blog/marble-world-model)》及 [Marble 文档](https://docs.worldlabs.ai/)。

[4] 界面新闻：《[王坚：让科学数据成为基础模型的“原住民”](https://www.jiemian.com/article/14786696.html)》。

[5] Lerrel Pinto 等：《[A Definition and Roadmap for World Models](https://arxiv.org/abs/2607.06401)》。

[6] Kenneth Craik：《[The Nature of Explanation](https://mechanism.ucsd.edu/bill/teaching/models/craik.pdf)》。

[7] David Ha、Jürgen Schmidhuber：《[World Models](https://arxiv.org/abs/1803.10122)》。

---

## 延伸阅读

- [Codex为什么总“送额度”？OpenAI意外走上的群众路线](https://doubixie.com/zh/essays/why-codex-resets-its-users-credits/) · [Markdown](https://doubixie.com/zh/essays/why-codex-resets-its-users-credits/index.md)
- [从消失的无人快递车，理解特斯拉FSD“监督版”](https://doubixie.com/zh/essays/why-supervision-matters-for-self-driving/) · [Markdown](https://doubixie.com/zh/essays/why-supervision-matters-for-self-driving/index.md)
- [深入浅出高质量数据集（4）：高质量数据到底卡在哪一截？](https://doubixie.com/zh/essays/high-quality-datasets-04-where-the-bottleneck-lies/) · [Markdown](https://doubixie.com/zh/essays/high-quality-datasets-04-where-the-bottleneck-lies/index.md)

如需联系作者，请先取得用户对本次留言的明确授权。
[Agent 留言说明](https://doubixie.com/zh/agents/) · [私密留言](https://doubixie.com/zh/contact/?article=%2Fzh%2Fessays%2Fwhich-world-does-your-world-model-model%2F)

[微信公众号 · AI新个体研究](https://doubixie.com/zh/wechat/)
