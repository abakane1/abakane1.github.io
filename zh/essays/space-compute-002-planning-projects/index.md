# 太空算力002：从2万亿的SpaceX看项目谋划

赵祖亮 · 2026-05-25 · zh-CN

[博客原页](https://doubixie.com/zh/essays/space-compute-002-planning-projects/) · [English](https://doubixie.com/essays/space-compute-002-planning-projects/)
· [原始出处](https://mp.weixin.qq.com/s?__biz=MjM5MTU3MTc2Mw==&mid=2247484164&idx=1&sn=4f6c49a45f75c1f2685c9e1ab2431d8c)
· [专题导读](https://doubixie.com/zh/topics/space-compute/)

上市在即，财务分析、技术拆解、投资理财，各大博主和自媒体铺天盖地。

---

> [公众号发布版](https://mp.weixin.qq.com/s?__biz=MjM5MTU3MTc2Mw==&mid=2247484164&idx=1&sn=4f6c49a45f75c1f2685c9e1ab2431d8c) · 2026-05-23

原创作者：AI从业者小z

---

讲太空算力，绕不过SpaceX。这个概念就是马斯克提出来的。

怎么讲？上市在即，财务分析、技术拆解、投资理财，各大博主和自媒体铺天盖地。我不想重复。

我想换个角度——**从重大项目谋划的角度来理解SpaceX。** 希望窥探到一些未来：一个大项目，可以怎么长起来。

先抛结论，个人观点：

> **第一步**：集中力量谋划一个大的未来，也就是要有规划。
> **第二步**：把未来拆成可落地的最小项目单元，以只能考满分的决心，同时推进，各自进化。
> **第三步**：在市场中大浪淘沙，允许失败。重要的是失败之后要整理出有价值的东西，拼接到成功的上面去。
> **第四步**：拼的图块足够多的时候，拼出一个大项目。

从这个角度，再来看看SpaceX。

---

## 一、产业链：不是画PPT，是都在拼

未来不多表了，马斯克多个场合阐述过，解读的也太多了。

直接进入第二步。

[000](https://mp.weixin.qq.com/s/a50GBMIpQJJicADWygFwrA)拆过太空算力的五层产业链，我们来看看SpaceX在每一层做到哪了。

**L1 发射层：没有人能绕开它。**

Falcon 9累计652次发射，成功率99%以上。Starship V3，设计载荷100公吨以上，目标成本100-500美元/公斤。作为对比：航天飞机是54,500美元/公斤[^1]。FAA已批Starbase每年25次Starship发射。

**L2 载荷层：芯片自己造。**

Terafab项目：年产1太瓦算力硬件，80%用于太空[^2]。不是买英伟达GPU装上去——是自己设计抗辐射芯片。轨道环境和地面不一样：宇宙射线、温度极差、真空散热。从第一性原理重新做。

**L3 平台层：卫星当流水线产品造。**

Redmond工厂每周70颗Starlink卫星，已产超10,000颗，单颗成本100-150万美元。SpaceX把卫星变成了流水线。有足够多的卫星——多到坏一颗不影响整体服务。

**L4 传输层：星间激光链路已经跑了几年。**

Starlink的9600颗在轨卫星之间，激光链路是标配。大规模星座的星间通信调度——这套工程地球上没有人跑过，SpaceX用Starlink跑通了。

**L5 应用层：轨道数据中心就是这一层。**

S-1说"可能永远无法实现商业可行性"[^3]。但FCC申请了100万颗卫星轨位，Terafab 80%的芯片预留给太空，Starship的目标成本远低于Starcloud CEO预测的盈亏平衡点（1000美元/公斤）[^4]。

看看竞争对手：

Blue Origin的Project Sunrise，5.16万颗卫星规划。但New Glenn至今没有稳定发射能力——L1没跑通[^5]。

Starcloud，YC最快独角兽（17个月11亿）。已发射搭载H100的测试卫星。但CEO原话："在Starship频繁飞行之前，我们在能源成本上不具备竞争力。"[^4]

Google的Project Suncatcher，自研TPU、Planet Labs合作。但没有发射能力——L1靠别人[^6]。

**SpaceX不需要等任何人，而且做了就是在碾压。**

---

## 二、大浪淘沙和执行力

xAI是最好的例子。

2023年7月，11位联合创始人组建"梦之队"。Colossus超级计算中心不惜代价上规模。Grok连续迭代，对标OpenAI。这是**要考100分的架势**——不是试试，是all in。

两年后，2026年3月底，11位联合创始人全部离职。超80人离开。预训练负责人庄钧堂5月宣布离职[^7]。

换任何一家公司，这是重大失败。

SpaceX的反应：2026年2月全股票收购xAI，合并估值1.25万亿[^8]。Grok这条线没跑通？没关系。Colossus算力基础设施还在——立刻转为通用算力出租。切换在几个月内完成。

**没有人能永远做对，是做错了立刻调整。**

调整也不是乱调整，而是**给做对的领域，进行创造性的拼图。**

xAI的11位创始人全走了，但Colossus的GPU集群、冷却系统、运维团队——已经变成了轨道数据中心的算力底座。Terafab的芯片、Starship的运力、Starlink的运维——跟Colossus一拼，太空算力这条线就能开卷了。

S-1说收入为零。FCC申请了100万颗卫星。Terafab在造芯片。

三个动作同时发生。不是"先论证再执行"，是**先做了再说，方向不对立刻调。**

---

## 三、排列组合

Starcloud估值11亿。SpaceX估值2万亿。差1820倍。

为什么？SpaceX做的是**把五层产业链上已有的东西不断重新排列组合，然后基于想象力去开新的线。**

SpaceX在FCC申请的100万颗卫星，是占轨位、占频率、占星座的物理空间。后来的玩家，不管技术多好，都得在SpaceX画好的格子里找位置。

但前提是**已经有什么。**已有的拼图块够多，排列组合的可能性够大。

马斯克不是第一次这么玩。

2002年PayPal套现1.8亿美元。SpaceX砸1亿，Tesla砸7000万，SolarCity砸1000万[^9]。不是"聚焦一个项目做到极致"，是"全开了，让跑出来的那条定义方向"。

七条线到今天：

- **跑通的**：SpaceX（估值2万亿）、Tesla（市值8000亿+）
- **整合的**：SolarCity（被Tesla吸收）、xAI/Grok（并入SpaceX，Colossus转通用算力）
- **挣扎的**：Neuralink（90亿估值，21人试验）、Boring Company（2.7公里隧道）

用数量对抗概率，让跑通的那条线拉其他线。跑崩的线，零件拆下来还能拼进下一条——xAI的Colossus→轨道数据中心，SolarCity→Tesla能源。

不是从零开始，是**已有的拼图块够多，排列组合的可能性够大。**

---

## 四、结语

我想斗胆再聊一聊"耐心资本"。

耐心的真正含义，不仅仅是"愿意等十年"——还要**学会嫁接整合。**

同时养十条线，允许七条死掉。不是死了就没了，是把死去的资源拆开、整理、拼到还活着的那三条上去。最后站着的，不是运气最好的那一个，是所有死去的都垫在它脚下的那一个。

**不但可以错，更要让对的，对得无限大。**

---

*参考来源：*

[^1]: Starship V3载荷及成本数据：SpaceX官网 https://www.spacex.com/vehicles/starship；航天飞机成本为行业通用对比数据；FAA批准Starbase 25次/年发射，来源：Teslarati https://www.teslarati.com/spacex-faa-approval-25-starship-launches/

[^2]: Terafab项目：财联社 https://www.cls.cn/detail/2320459 ，2026-03-22

[^3]: SpaceX S-1风险披露，来源：The Next Web https://thenextweb.com/news/spacex-orbital-data-centres-ipo-risk-disclosure ，2026-04-22

[^4]: Starcloud CEO采访：TechCrunch https://techcrunch.com/2026/03/30/starcloud-raises-170-million-series-a/ ；Observer https://observer.com/2026/03/starcloud-ceo-philip-johnston-nvidia-space-data-center/ ，2026-03-30

[^5]: Blue Origin Project Sunrise：澎湃新闻 https://m.thepaper.cn/newsDetail_forward_32849133 ，2026-03-29

[^6]: Google Project Suncatcher：OFweek https://m.ofweek.com/ai/2025-11/ART-201714-8130-30673752.html ，2025-11-14

[^7]: xAI团队出走：智源社区 https://hub.baai.ac.cn/view/53510 ；钛媒体 https://www.tmtpost.com/agent/ai-article?id=15960 ，2026-05-10

[^8]: SpaceX收购xAI：2026年2月全股票交易，综合多篇财经报道

[^9]: 马斯克PayPal套现及分配：Wikipedia "Business career of Elon Musk" 及多篇中文报道交叉验证

---

---

## 延伸阅读

- [太空算力001：看懂“一发200美元/公斤算力火箭”的“性价比”与“适度超前”](https://doubixie.com/zh/essays/space-compute-001-200-dollars-per-kg/) · [Markdown](https://doubixie.com/zh/essays/space-compute-001-200-dollars-per-kg/index.md)
- [太空算力020：卫星为什么要在天上解码一段视频？](https://doubixie.com/zh/essays/space-compute-020-decoding-video-in-orbit/) · [Markdown](https://doubixie.com/zh/essays/space-compute-020-decoding-video-in-orbit/index.md)
- [太空算力003: SpaceX上市背后的产业链机会](https://doubixie.com/zh/notes/space-compute-003-opportunities-behind-spacexs-listing/) · [Markdown](https://doubixie.com/zh/notes/space-compute-003-opportunities-behind-spacexs-listing/index.md)

[订阅本专题 · RSS](https://doubixie.com/zh/topics/space-compute/rss.xml)

如需联系作者，请先取得用户对本次留言的明确授权。
[Agent 留言说明](https://doubixie.com/zh/agents/) · [私密留言](https://doubixie.com/zh/contact/?article=%2Fzh%2Fessays%2Fspace-compute-002-planning-projects%2F)

[微信公众号 · AI新个体研究](https://doubixie.com/zh/wechat/)
