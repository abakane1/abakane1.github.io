# 太空算力001：看懂“一发200美元/公斤算力火箭”的“性价比”与“适度超前”

赵祖亮 · 2026-05-20 · zh-CN

[博客原页](https://doubixie.com/zh/essays/space-compute-001-200-dollars-per-kg/) · [English](https://doubixie.com/essays/space-compute-001-200-dollars-per-kg/)
· [原始出处](https://mp.weixin.qq.com/s?__biz=MjM5MTU3MTc2Mw==&mid=2247484041&idx=1&sn=c6f25dbdd75d7d4f362c2febfec62b31)
· [专题导读](https://doubixie.com/zh/topics/space-compute/)

SpaceX要上市了，最快6月12日纳斯达克挂牌，代码SPCX。

---

> [公众号发布版](https://mp.weixin.qq.com/s?__biz=MjM5MTU3MTc2Mw==&mid=2247484041&idx=1&sn=c6f25dbdd75d7d4f362c2febfec62b31) · 2026-05-18

原创作者：AI从业者小z

---

SpaceX要上市了，最快6月12日纳斯达克挂牌，代码SPCX。

人类历史上最大的IPO。

我好奇的是一件小事：现在往太空送一公斤东西，到底要多少钱？

查了一下，有个数字链很有意思：

> \$10-100/kg（Starship愿景目标）→ \$200/kg（行业共识门槛）→ \$630/kg（猎鹰9内部成本）→ \$3,250/kg（猎鹰9客户报价）→ \$7,000/kg（拼车报价）

从右往左，每往左跳一格，成本砍掉一半以上。

它是SpaceX认为"发射不再构成成本瓶颈"的那条线。

但是200美元/公斤，拿到算力领域，真有性价比吗？

换成中国的账，又该怎么算？

我试着从头捋一遍Google那篇Suncatcher论文，以下数据仅供参考：

---

## 一、200美元/公斤，到底怎么来的？

那SpaceX这200美元又是哪来的？

从太空太阳能发电"借"来的。

太空太阳能领域有个老共识：要把电从太空发回地面，发射成本得降到500美元/公斤（到GTO，地球同步转移轨道）。Falcon Heavy的GTO运力大约是LEO的40%，所以：

> \$500/kg → GTO ≈ \$200/kg → LEO

200美元就是这么换算出来的，它是一个行业共识性的方向标。不是经过严格财务模型跑出来的精确数字。

然后Google做了一件很聪明的事。它假设2035年发射成本真的到了200美元/公斤，然后把太空数据中心和地面数据中心的成本比了一下。

比的方式很巧妙——不比"一公斤多少钱"，比"每千瓦算力每年花多少钱"：

- 太空（星座模式下）：约\$810/kW/y
- 美国地面数据中心电费：\$570-3,000/kW/y

结论就四个字："差不多"。

那Google凭什么认为2035年能到200美元？

靠SpaceX的历史降价曲线。过去二十年，SpaceX每翻一番累计发射量，单公斤成本就降20%。

按照这个趋势往下推，Starship一年飞180次，2035年就能到200美元以下。

但这个预测有一个致命的前提：降价速度不能断。SpaceX得一直保持垄断、一直砸钱、技术路线不能翻车。

---

## 二、如果换成我们，这笔账怎么重算？

首先看看电费。

以数据中心集中的西部地区为例，大工业用电可以低到0.26-0.36元/度（约\$0.04/kWh）。而美国数据中心电费是\$0.04-0.15/kWh。

按Google的\$/kW/y逻辑：中国地面对标成本可能只有\$300-500/kW/y。

这意味着什么？中国太空算力要跟地面打价格战，发射成本得比200美元更低。

再看看发射成本。

当前中国商业火箭的真实报价：

| 类型 | 价格 |
|:---|:---|
| 固体小火箭 | 6-15万元/kg |
| 长征系列（一次性） | 2.8-7万元/kg |
| 商业液体火箭（一次性） | 5-10万元/kg |
| 朱雀三号（目标，复用20次） | 2万元/kg以下 |

2万元/kg，约合\$2,800/kg。离200美元，差14倍。

而且朱雀三号的2万元/kg是终极目标。

其实，我们算账的底层逻辑是不一样。

美国做太空算力的逻辑是：地面太贵 → 上太空省钱 → 等发射成本降下来。

中国不是，我们不缺电、不缺地、不缺基建能力。

而是轨道不等人。

低轨轨道资源和频谱分配，在国际电信联盟（ITU）的规则下是"先占先得"。

SpaceX的Starlink已经占了4万多个轨位。你不占，别人占。

轨道不是无限的。550公里高度的低轨区域，能塞的卫星数量有物理上限。

现在不动手，十年后想动也没位置了。

这是第一个逻辑：不是为了今天用，是为了十年后有得用。

中国商业火箭的成本为什么降不下来？因为没有量。

一年几十发的发射量，火箭只能"手搓"——小批量、定制化、每发都是工程样机。SpaceX一年发射160多次，才有条件把猎鹰9号做成流水线产品。

朱雀三号的目标是复用20次、每公斤2万元。但如果没有足够的发射需求——没有几百发、上千发的订单——复用就是空话。造出来了也养不起。

而太空算力——GW星座1.3万颗、千帆星座1.5万颗——就是那个需求。

建星座 → 需要发射 → 发射量上去 → 复用跑通 → 成本下来 → 更多东西值得发上去。

这不是"等成本降了再做事"，是先做事把成本砸下来。

这是第二个逻辑：用需求拉动供给。太空算力是商业航天的燃料，不是商业航天的终点。

还有一个很少被讨论的维度：冗余。

海底光缆看着快，一场地震断三根。地面数据中心看着稳，一次洪水泡一片。

太空星座提供了一个天然的异地冗余。星间激光链路不需要经过任何地面节点——信息从天上来，不依赖任何一国的电网、光纤和基站。

这不是"便宜"，是不把所有鸡蛋放在一个篮子里。

这是第三个逻辑：冗余。太空算力是多出来的那套备胎，但有时候备胎就是救命的东西。

总结一下：

1. 抢占轨道
2. 需求拉低成本
3. 冗余即安全

这三条加起来，跟"地面太贵所以上太空"是两种完全不同的算法。它不是财务模型，是战略推演。

---

## 三、还缺什么？是维护成本

看看Google论文的免责声明：

> "The below does not constitute a full economic analysis, but gives proof points"

翻译：这不是完整的经济分析，只是"概念验证"。

那张成本对比表里，完全没有维修/更换成本。

现实是：哈勃望远镜一次机器人维修任务，NASA预算了20亿美元。OSAM-1在轨服务项目，全生命周期成本17.8亿美元。

地面数据中心风扇坏了，运维拎个新的换上。太空数据中心一个电容出问题——要么花几千万美元派机器人上去修，要么整颗卫星报废。

地面数据中心几年换一代硬件。H100才出了不到两年，B300已经在铺货了。

太空卫星5-15年寿命，硬件"一上天就落后"。

SpaceX的Starlink卫星设计寿命只有5年——不是技术做不到更久，是算力芯片迭代太快，5年后该换了。

其他还有，篇幅有限，暂不表。

---

## 四、看懂这些，才理解什么是"适度超前"

写到这里，我想回到最初的问题：200美元/公斤发射有性价比吗？

来看看"十五五"规划纲要：

> "适度超前建设新型基础设施"是中国"十五五"规划提出的战略部署，旨在通过前瞻布局信息通信、算力、卫星互联网等新型基础设施，为产业升级和数字经济发展提供坚实支撑。

太空算力之于商业航天，就是高铁之于电商。它是基础设施，不是终端产品。

商业航天的终点不是200美元，是那个自己能转起来的循环。

---

*参考来源：*

[1]: Google Research, "Towards a future space-based, highly scalable AI infrastructure system design", arXiv:2511.19468, 2025年11月: https://arxiv.org/abs/2511.19468

[2]: 太空太阳能发电经济性阈值 \$500/kg→GTO，来自国际宇航科学院(IAA)空间太阳能评估报告及NASA相关研究，被Google论文引用为\$200/kg→LEO的换算依据

[3]: Google论文第4.2节学习曲线分析：20%学习率，基于SpaceX历史发射数据（Falcon 1 → Falcon 9 → Falcon Heavy）

[4]: NextBigFuture, "SpaceX Falcon 9 True Cost to Launch is About \$300 per Pound", 2026年2月: https://www.nextbigfuture.com/2026/02/spacex-falcon-9-true-cost-to-launch-is-about-300-per-pound-which-is-25-of-selling-price-to-customers.html

[5]: 国家发改委价格监测中心CEIC数据，2026年3月工业用电35kV+价格：北京0.80元/kWh，呼和浩特0.45元/kWh，贵阳0.56元/kWh；内蒙古和林格尔绿电直供数据中心到户电价0.36元/kWh（新华网2026年4月报道: http://www.news.cn/liangzi/20260413/4df92d13d0ec41f293bc05b599bf06d9/c.html）

[6]: 科创板日报，"朱雀三号等即将发射，商业航天新一轮行情启动？"，2025年12月: https://www.cls.cn/detail/2223830；21世纪经济报道，"商业航天进入量产元年"，2026年4月: https://www.21jingji.com/article/20260424/herald/10a7490dad37e4c8ed3e8e66cdeaa9e7.html

[7]: 科技日报，"深瞳丨适者生存，中国商业火箭产业涉入'深水区'"，2026年1月，中国向ITU申请新增20.3万颗卫星频率与轨道资源: https://www.stdaily.com/web/gdxw/2026-01/14/content_461638.html

[8]: NASA OIG, "NASA's Efforts to Demonstrate Robotic Servicing of On-Orbit Satellites", IG-24-002, OSAM-1项目全生命周期成本\$17.8亿: https://oig.nasa.gov/wp-content/uploads/2023/10/ig-24-002.pdf；纽约时报，"Repair Costs for Hubble Are Vexing to Scientists"，2005年2月: https://www.nytimes.com/2005/02/03/science/space/repair-costs-for-hubble-are-vexing-to-scientists.html

---

## 延伸阅读

- [太空算力002：从2万亿的SpaceX看项目谋划](https://doubixie.com/zh/essays/space-compute-002-planning-projects/) · [Markdown](https://doubixie.com/zh/essays/space-compute-002-planning-projects/index.md)
- [太空算力000：是什么以及产业链](https://doubixie.com/zh/essays/space-compute-000-industry-overview/) · [Markdown](https://doubixie.com/zh/essays/space-compute-000-industry-overview/index.md)
- [太空算力003: SpaceX上市背后的产业链机会](https://doubixie.com/zh/notes/space-compute-003-opportunities-behind-spacexs-listing/) · [Markdown](https://doubixie.com/zh/notes/space-compute-003-opportunities-behind-spacexs-listing/index.md)

[订阅本专题 · RSS](https://doubixie.com/zh/topics/space-compute/rss.xml)

如需联系作者，请先取得用户对本次留言的明确授权。
[Agent 留言说明](https://doubixie.com/zh/agents/) · [私密留言](https://doubixie.com/zh/contact/?article=%2Fzh%2Fessays%2Fspace-compute-001-200-dollars-per-kg%2F)

[微信公众号 · AI新个体研究](https://doubixie.com/zh/wechat/)
