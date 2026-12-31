# 太空算力014：算力到底该用什么来量？

赵祖亮 · 2026-11-16 · zh-CN

[博客原页](https://doubixie.com/zh/essays/space-compute-014-measuring-compute/) · [English](https://doubixie.com/essays/space-compute-014-measuring-compute/)
· [原始出处](https://mp.weixin.qq.com/s?__biz=MjM5MTU3MTc2Mw==&mid=2247485961&idx=1&sn=c877b121b22f91aa838a7901b1cb13a9)
· [专题导读](https://doubixie.com/zh/topics/space-compute/)

11月10日，广发海外电子通信一份报告上有一个数据：预计SpaceX到2028年将部署约5GW太空算力，对应约1万柜计算设备。

---

11月10日，广发海外电子通信一份报告上有一个数据：预计SpaceX到2028年将部署约5GW太空算力，对应约1万柜计算设备。来源[1]

![广发证券关于 SpaceX 的预测节选](https://doubixie.com/essays/space-compute-014-measuring-compute/figure-01.jpg)

公开转载页的关键句裁切、分行拼排，原文未重绘。5GW为预测部署规模。来源：韭研公社，2026-11-10。

而科技日报今年2月报道三体计算星座首发任务时，用的是另一套数字：单星最高744TOPS，整体在轨算力5POPS。来源[2]

![配图 2：公开转载页的关键句裁切、分行拼排，原文未重绘](https://doubixie.com/essays/space-compute-014-measuring-compute/figure-02.jpg)

同页两处原文局部，省去中间无关段落，保留首发任务与披露日期。来源：科技日报，新华网2026-02-13转载。

一个是未来预测，一个是当时的在轨披露。

但先不谈进度，同样在太空算力领域，为什么有人用GW，有人用TOPS？

或者，5GW又能换成多少POPS？

这个度量衡问题，把我卡住了。

![Starcloud-1 项目网页所用的发射视频画面](https://doubixie.com/essays/space-compute-014-measuring-compute/figure-03.jpg)

Starcloud-1项目页面所用的发射视频封面，画面标注Bandwagon-4。来源：Starcloud官网；非算力性能测试图。

● ● ●

那首先，肯定是能找到的，报道中出现过的，太空算力的几类口径摆在一起看看。

| 口径 | 常见写法与例子 | 实际在量什么 |
| --- | --- | --- |
| 设备数量 | 多少颗卫星、多少柜设备、多少块芯片；如三体首发12星、Starcloud-1搭载H100 | 部署或计划部署的硬件数量，能力还取决于配置 |
| 功率规模 | kW、MW、GW；如广发预测的约5GW | 供电或用电容量，需要区分系统边界与峰值、持续值 |
| 运算吞吐 | TOPS、POPS、FLOPS；如744TOPS、5POPS | 每秒运算次数，需要说明运算类型、精度与测试条件 |
| 模型规模 | 多少亿参数；如三体部署的80亿参数模型 | 模型大小，不直接等于运行速度或计算性能 |
| 任务表现 | 处理时长、识别准确率等 | 在具体任务中算得多快、结果怎样 |

三体的模型与任务信息见前述科技日报报道；H100搭载情况见Starcloud官方介绍[3]。这些指标并非都在直接测量算力，都被用来说明项目的规模和能力。

把它们放在一起，会发现一个有意思的现象：**太空算力这样一种新的基础设施，正在借用各个组成行业的尺子，解释自己。**

在这些报道里，电力行业量功率，计算机行业量运算，航天行业数卫星。每把尺子都能量到一部分，从这些部分到整体，还需要把关系接起来。

● ● ●

这些差异，有技术上的原因，也有工程和产业上的考量。

计算本身就有不同做法。同一块英伟达B200，联想公布的FP16稠密计算性能为2.25PFLOPS，FP4结构化稀疏计算则为18PFLOPS。数字差八倍，硬件没换，精度和计算条件变了。低精度和稀疏计算有实际价值，但不能把这种差异直接理解成所有任务都快八倍。产品规格[4]

![配图 4：计算本身就有不同做法](https://doubixie.com/essays/space-compute-014-measuring-compute/figure-04.jpg)

B200规格原页。表中斜线前后分别是不启用／启用结构化稀疏的数值，底部脚注保留。来源：Lenovo Press。

到了工程层面，芯片能算多少次，还得看卫星能否供得起电、排得出热。前面几篇讨论过，算力载荷增加，太阳翼、储能、供配电和散热系统都要跟上。功率因此成为设计和建设的重要入口。

![配图 5：到了工程层面，芯片能算多少次，还得看卫星能否供得起电、排得出热](https://doubixie.com/essays/space-compute-014-measuring-compute/figure-05.jpg)

SpaceX AI1早期概念图局部，中文说明为本篇添加。用于说明太阳翼、计算载荷和展开式散热器的关系，不作为当前规格或在轨实测。来源：Light Reading，2026-08-25。[7]

产业参与者又各有自己的账。广发报告从机柜和功耗估算规模，接着讨论PCB、散热、组装和太阳能供应链。对这些环节，GW便于推算配套需求；计算设备供应商更关注性能，服务买方则关心任务完成时间、质量和费用。报告公开转载[1]

![配图 6：产业参与者又各有自己的账](https://doubixie.com/essays/space-compute-014-measuring-compute/figure-06.jpg)

报告将算力建设映射至PCB、散热、组装和太阳能供应链。图为原页条目左侧局部，右侧后文略；仅展示报告关注点，不代表供应订单已确认。来源：韭研公社公开转载，2026-11-10。

所以，这些口径并非随意选择。

它们既反映技术差异，也带着各个行业原有的关注点。

大家现在看太空算力，往往还是从自己熟悉的那一部分看过去。

● ● ●

但我觉得，随着它成为完整的基础设施，最终还是会走向一套共同的度量衡，而且核心会回到运算本身。

GW刻画的是功率规模，离计算能力还隔着芯片、软件和工作负载。

Token更贴近模型与应用的输入输出，用它作为整个算力体系的基础尺度，又会受具体模型和任务影响。

相比之下，运算更接近这种资源本身的含义。

当然还比较远，这需要把运算类型、精度和测量方法约定清楚，让不同设备提供的同类能力能够相互比较。

现有TOPS、FLOPS提供了起点，围绕它们还需要形成共同认可的能力、质量和交付标准。

这让我想到电之于工业。

发电技术可以不同，工厂设备也各不相同，功率和电量却有共同的计量依据，电表也有相应的检验标准。工厂买电，不必先研究每座电厂的发电机配置，就能核算用量和成本。电力计量说明[5]、IEC电能表标准[6]

![配图 7：工厂买电，不必先研究每座电厂的发电机配置，就能核算用量和成本](https://doubixie.com/essays/space-compute-014-measuring-compute/figure-07.jpg)

机械式电表。来源：美国能源信息署（EIA）电力计量说明，原页注明为图库图片。

算力如果也要成为广泛供应的基础资源，使用者就应当能够按需要获得它。无论来自地面还是太空，采用哪种芯片，都能依据共同的标准知道买到了什么。

然后我还有有个习惯，从远景来看行业还缺什么：

如果有一天，各种数字服务背后的算力都运行在太空，庞大的计算设施分布在轨道上，地球更多留给居住、生活和消费，会是怎样一种图景？

人在地面学习、创造、相聚，支撑这些活动的计算从太空送达。我们仰望星空时，那里除了探索的目的地，也有正在为日常生活工作的设施。

我觉得，这样的未来很美好。地球上的人，像今天用电一样，使用来自太空的算力。

**让不同系统提供的运算有一套公认的计量标准，就是朝这个未来要走的一步。**

封面由AI辅助绘制，为概念插画。

资料来源

[1] 广发海外电子通信报告公开转载
https://www.jiuyangongshe.com/a/3ftplwyt15f

[2] 科技日报三体计算星座报道（新华网转载）
https://www3.xinhuanet.com/tech/20260213/269a5565afda44a48c527c05f9868cfb/c.html

[3] Starcloud-1官方介绍
https://www.starcloud.com/starcloud-1

[4] Lenovo Press B200产品规格
https://lenovopress.lenovo.com/lp2226-thinksystem-nvidia-b200-180gb-1000w-gpu

[5] EIA电力计量说明
https://www.eia.gov/energyexplained/electricity/measuring-electricity.php

[6] IEC 62053-21电能表标准公开说明
https://webstore.iec.ch/en/publication/28660

[7] Light Reading：SpaceX AI1早期方案配图
https://www.lightreading.com/satellite/with-nvidia-on-board-spacex-orbital-data-centers-to-hit-significant-scale-in-2028

---

## 延伸阅读

- [太空算力015：上海的中科天算，从星载计算机走向太空计算平台](https://doubixie.com/zh/essays/space-compute-015-zhongke-tiansuan/) · [Markdown](https://doubixie.com/zh/essays/space-compute-015-zhongke-tiansuan/index.md)
- [太空算力013：北京的辰光一号，有能力，才有选择](https://doubixie.com/zh/essays/space-compute-013-chenguang-1/) · [Markdown](https://doubixie.com/zh/essays/space-compute-013-chenguang-1/index.md)
- [广东和青海，为什么都把“词元工厂”写进算力规划？](https://doubixie.com/zh/essays/guangdong-qinghai-token-factories/) · [Markdown](https://doubixie.com/zh/essays/guangdong-qinghai-token-factories/index.md)

[订阅本专题 · RSS](https://doubixie.com/zh/topics/space-compute/rss.xml)

如需联系作者，请先取得用户对本次留言的明确授权。
[Agent 留言说明](https://doubixie.com/zh/agents/) · [私密留言](https://doubixie.com/zh/contact/?article=%2Fzh%2Fessays%2Fspace-compute-014-measuring-compute%2F)

[微信公众号 · AI新个体研究](https://doubixie.com/zh/wechat/)
