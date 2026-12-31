# 太空算力013：北京的辰光一号，有能力，才有选择

赵祖亮 · 2026-11-13 · zh-CN

[博客原页](https://doubixie.com/zh/essays/space-compute-013-chenguang-1/) · [English](https://doubixie.com/essays/space-compute-013-chenguang-1/)
· [原始出处](https://mp.weixin.qq.com/s?__biz=MjM5MTU3MTc2Mw==&mid=2247485910&idx=1&sn=bf9119aceadd8c662d10e3acf599766a)
· [专题导读](https://doubixie.com/zh/topics/space-compute/)

11月10日，北京星辰未来空间技术研究院公布了一条新进展：辰光一号技术试验卫星的在轨测试结果，近期通过第三方专业机构测评。消息提到270伏母线供电、国产加固服务器，以及液冷与石墨烯柔性辐射器配合的散热方案。

---

你好，我是赵祖亮

11月10日，北京星辰未来空间技术研究院公布了一条新进展：辰光一号技术试验卫星的在轨测试结果，近期通过第三方专业机构测评。消息提到270伏母线供电、国产加固服务器，以及液冷与石墨烯柔性辐射器配合的散热方案。[1]

![配图 1：消息提到270伏母线供电、国产加固服务器，以及液冷与石墨烯柔性辐射器配合的散热方案](https://doubixie.com/essays/space-compute-013-chenguang-1/figure-01.png)

公布的细节不多，我把之前几条消息汇总了一下，还是有点意思的。

谁在组织，谁做电源，谁做散热，谁把设备集成上天，到了天上又运行什么任务，都能找到对应的主体和阶段成果。

北京太空算力这条技术路线，有点具体了。

我把这段进展整理成了一张图。

![辰光一号研制与试验的时间线](https://doubixie.com/essays/space-compute-013-chenguang-1/figure-02.png)

图为作者依据公开披露整理。浅色框为后续工程方向。

● ● ●

**先把共同任务组织起来。**

2024年，北京星辰未来空间技术研究院发起成立，随后成立了轨道辰光公司。研究院与公司共同牵头，把科研机构和企业组织到太空数据中心创新联合体中。2025年11月，首批24家单位签署工作机制，当时辰光一号已经完成产品研制、进入总装试验。[2]

资金也在进入。顺灏股份2025年以1.1亿元参股轨道辰光，后续融资吸引了创投机构和北京相关产业基金。北京则围绕系统需求，继续组织太阳电池、抗辐照器件和航天器控制等课题攻关。[3]

共同任务、研发主体和资金支持逐渐接上，各家有了一个可以一起完成的工程。

![配图 3：共同任务、研发主体和资金支持逐渐接上，各家有了一个可以一起完成的工程](https://doubixie.com/essays/space-compute-013-chenguang-1/figure-03.jpg)

2025年11月27日，联合体工作机制签约现场。来源：北京国际科技创新中心。

**再把技术做成能够交付的设备。**

把服务器送上天，供电和散热都要重新适应空间环境。国科环宇承担辰光一号的载荷、综合电子、能源和流体回路散热等核心系统；福州大学团队参与高压电源模块研发，完成样机和环境试验，再交付随星入轨。[4]

下面这个，就是福大公布的电源模块样机。它把星上的高压电能转换成计算设备需要的低压电能。研究成果到了这里，已经有了明确的工程接口和交付对象。

![配图 4：下面这个，就是福大公布的电源模块样机](https://doubixie.com/essays/space-compute-013-chenguang-1/figure-04.png)

辰光一号DC-DC电源模块样机。来源：福州大学，2026年10月19日。

散热也有对应的承担者：国科环宇负责相关系统，石墨烯膜辐射器由北京石墨烯研究院研发。液体循环将服务器的热量带到辐射表面，再向外排出。11月公布的方案可承载6000瓦峰值热耗。[1][5]

**把各家的设备装到一起，送进真实环境。**

辰光一号由研究院与轨道辰光抓总设计，天仪空间负责整星研制，2026年7月24日发射入轨。[6]

这一步是核心：设备在地面分别做得出来，还要检验装在一起能否配合，经历发射后能否工作，在轨运行时会出现什么新问题。

真实的飞行，把各家的研发成果放到了同一场试验里。

![辰光一号发射](https://doubixie.com/essays/space-compute-013-chenguang-1/figure-05.jpg)

2026年7月24日发射现场。来源：天仪空间7月28日发布的新闻原图。

**在天上，也开始有具体任务。**

中科天塔搭载的“华山”健康管理模块，**利用卫星遥测数据，开展星上训练、状态预测和异常识别。**

我一开始以为是做啥健康呢，后来才发现。

它关注的是卫星自己的运行状况，让一部分分析和判断直接在星上完成。[7]

需求很好理解：卫星越来越多，地面不可能无限增加人手去逐项检查数据。星上计算要先在这样的实际任务中，证明自己能提高响应效率、减轻通信和运维负担。

![配图 6：需求很好理解：卫星越来越多，地面不可能无限增加人手去逐项检查数据](https://doubixie.com/essays/space-compute-013-chenguang-1/figure-06.jpg)

“华山”健康管理模块在轨试验报道配图，受访者供图。来源：中新社，中科院网站2026年8月26日转载。

从部件交付、整星发射，到应用试验，再到11月集中公布在轨测评结果，工程推进的线索已经连了起来。下一段，要看系统能否持续稳定地提供有效计算，怎样与更多卫星协同，再把这些能力变成可以交付的服务。

● ● ●

看到这里，我觉得都蛮有意思。

太空数据中心究竟能发展到多大，哪些任务适合放在天上，需要随着技术和成本变化继续判断。

但作出判断的前提，是自己有能力把关键环节跑一遍。

电源、散热、计算和控制，单独看都有各自的研发逻辑。

一个共同的工程任务，把它们组织起来，让高校面对真实工况，让企业完成系统交付，让工程团队知道问题究竟出在哪里。这些认识，要靠设备造出来、卫星飞上去、任务跑起来才能获得。

经过一轮工程，产品有没有改进，团队有没有积累，下一次任务能否做得更可靠、更有效率。沿着这些成果往下走，产业能力才会逐渐形成。

这种积累还有一层价值：未来的选择会更具体。适合先服务航天自身的任务，就先把这一块做深；条件成熟了，再扩大算力规模、承接更多应用。每往前走一步，都有自己的设备、数据和经验作为依据。

**要不要走太空数据中心这条路，得先有能力，才有选择。**

[太空算力012：太空算力写进国家规划，接下来怎么干？](https://mp.weixin.qq.com/s?__biz=MjM5MTU3MTc2Mw==&mid=2247485833&idx=1&sn=d4cff7eec9d6636d9cdd115a88f0a614&scene=21#wechat_redirect)

[太空算力011：特斯拉和SpaceX，为什么开始考虑合并？](https://mp.weixin.qq.com/s?__biz=MjM5MTU3MTc2Mw==&mid=2247485819&idx=1&sn=1442b3e999599008f93afa705e8c5b18&scene=21#wechat_redirect)

[太空算力010：让卫星电池用得久，还得算重量和运力](https://mp.weixin.qq.com/s?__biz=MjM5MTU3MTc2Mw==&mid=2247485723&idx=1&sn=51e980cffa9bf458279e93ab40169212&scene=21#wechat_redirect)

**资料来源**

[1] 北京日报：北京太空数据中心关键技术通过在轨验证，2026-11-10
https://www.beijing.gov.cn/fuwu/lqfw/gggs/202611/t20261110_4940708.html

[2] 北京国际科技创新中心：太空数据中心推进会及联合体机制，2025-11-28
https://www.ncsti.gov.cn/kjdt/xwjj/202511/t20251128_230415.html

[3] 顺灏股份投资公告；北京课题征集；上证报融资报道
https://static.cninfo.com.cn/finalpage/2026-01-14/1224931698.PDF

[4] 国科环宇核心系统研制披露，2026-07-25；福大电源模块交付，2026-10-19
https://www.ucas.com.cn/news/97

[5] 北京石墨烯研究院：辰光一号石墨烯辐射器随星应用，2026-07-24
https://www.bgi-graphene.com/article/644.html

[6] 天仪空间：辰光一号卫星成功发射，2026-07-28
https://cn.spacety.com/news/detail/63

[7] 中科院网站转载中新社：华山健康管理模块在轨实测，2026-08-26
https://www.cas.cn/cm/202608/t20260826_5119058.shtml

[3]补充：北京市科委课题征集
https://kw.beijing.gov.cn/zwgk/zcwj/202606/t20260611_4695801.html；上证报融资报道
https://finance.eastmoney.com/a/202611103927594380.html。

[4]补充：福州大学电源模块研发与交付
https://news.fzu.edu.cn/info/1011/126532.htm。

---

## 延伸阅读

- [太空算力014：算力到底该用什么来量？](https://doubixie.com/zh/essays/space-compute-014-measuring-compute/) · [Markdown](https://doubixie.com/zh/essays/space-compute-014-measuring-compute/index.md)
- [太空算力012：太空算力写进国家规划，接下来怎么干？](https://doubixie.com/zh/essays/space-compute-012-what-chinas-national-plan-changes/) · [Markdown](https://doubixie.com/zh/essays/space-compute-012-what-chinas-national-plan-changes/index.md)
- [太空算力003: SpaceX上市背后的产业链机会](https://doubixie.com/zh/notes/space-compute-003-opportunities-behind-spacexs-listing/) · [Markdown](https://doubixie.com/zh/notes/space-compute-003-opportunities-behind-spacexs-listing/index.md)

[订阅本专题 · RSS](https://doubixie.com/zh/topics/space-compute/rss.xml)

如需联系作者，请先取得用户对本次留言的明确授权。
[Agent 留言说明](https://doubixie.com/zh/agents/) · [私密留言](https://doubixie.com/zh/contact/?article=%2Fzh%2Fessays%2Fspace-compute-013-chenguang-1%2F)

[微信公众号 · AI新个体研究](https://doubixie.com/zh/wechat/)
