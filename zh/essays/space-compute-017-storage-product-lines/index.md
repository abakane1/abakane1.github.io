# 太空算力017：太空算力开始有自己的存储产品线了

赵祖亮 · 2026-11-23 · zh-CN

[博客原页](https://doubixie.com/zh/essays/space-compute-017-storage-product-lines/) · [English](https://doubixie.com/essays/space-compute-017-storage-product-lines/)
· [原始出处](https://mp.weixin.qq.com/s?__biz=MjM5MTU3MTc2Mw==&mid=2247486011&idx=1&sn=2ba5117772c369a64e9da1294722e2f6)
· [专题导读](https://doubixie.com/zh/topics/space-compute/)

11月17日，群联电子在芝加哥发布了一系列面向商业航天的固态硬盘，叫 Pascari Space。

---

你好，我是赵祖亮。

11月17日，群联电子在芝加哥发布了一系列面向商业航天的固态硬盘，叫 Pascari Space。

首先这里说一下。

很多人容易把它跟做 NAS 的群晖弄混，两个名字只差一个字。群联做的是固态硬盘，以及硬盘里负责管理闪存的主控芯片。¹

同时，把硬盘送上天，群联去年就做过。

2025年，Lonestar 有过一项月面任务，用的就是群联给它定制的存储设备。¹

既然去年就上过天了，今年这条新闻，又有什么不一样？

我觉得，区别就在这里：**去年是一次月面任务定制了群联的硬盘，今年打开它的产品目录，里面已经单独列出一栏，叫“轨道数据中心”。**²

![群联的 Pascari Space 存储产品](https://doubixie.com/essays/space-compute-017-storage-product-lines/figure-01.jpg)

群联官网的 Pascari Space 产品家族展示图。上排三款均面向轨道数据中心。来源：群联。²

前面写上海的中科天算[太空算力015：上海的中科天算，从星载计算机走向太空计算平台](https://mp.weixin.qq.com/s?__biz=MjM5MTU3MTc2Mw==&mid=2247485995&idx=1&sn=9964aac20898093b32fc27825437a6ca&scene=21#wechat_redirect)，是怎么从星载计算机一步步做到太空计算平台。³

这次我想到说的是。

算力开始上天，原本装在整机里、不太起眼的存储，也开始有自己的产品线了。

● ● ●

群联把这批产品分成了三类。看规格时，有一个细节挺有意思：容量最大的那款，能承受的工作温度范围，反而比容量小的那款窄。

用在航天器飞行关键部位的 SP-F100，容量最高 1 TB，标称工作温度是零下40℃到105℃。

给轨道数据中心做的 SP-C200，单盘最高 128 TB，标称工作温度却是 0℃到70℃。

两者之间，还有面向航天器日常系统和星上计算机的主存储 SP-M100，温度范围和容量都落在中间。²

![三款 Pascari Space 硬盘的容量和额定工作温度](https://doubixie.com/essays/space-compute-017-storage-product-lines/figure-02.png)

群联三款代表型号的标称工作温度和容量。同为固态盘，适用环境不同。按群联规格页整理。²

把它们排在一起，就很容易理解。

航天器上有些部位环境恶劣，容量小一点没关系，盘首先得可靠。

到了星上计算机，任务跑起来后数据频繁读写，就得在读写性能和寿命之间找平衡。

再到轨道数据中心，需要留存、供后续任务调用的数据多了，同样一个盘位能装下多少容量，就成了要专门解决的问题。

过去笼统说一句“航天器需要存储”，这些不同的要求都混在一起。现在，存储厂商已经把它们拆开了，而且愿意按不同用途分别做产品。

● ● ●

看到这里，我想起地面上的存储产业。

一台 AI 服务器里，光说“需要存储”，其实说不清楚要什么。

GPU 算得快，数据得跟得上，所以加速卡要用高带宽的 HBM；服务器跑程序，还得有 DDR 内存；模型和数据集断电后也得留着，这又是 NAND 固态硬盘的活。看起来都跟存数据有关，落到产业里，其实是几门很不一样的生意。⁴

![配图 3：GPU 算得快，数据得跟得上，所以加速卡要用高带宽的 HBM](https://doubixie.com/essays/space-compute-017-storage-product-lines/figure-03.jpg)

HBM 和 DDR 主存都是 DRAM；负责长期保存数据的 SSD 用的是 NAND 闪存。按美光数据中心产品目录整理，非服务器布线图。⁴

这里面有个先后关系。

不是因为存储厂商先把产品分细了，计算机才有这么多用法。

而是反过来，是计算设备越铺越多、要干的活越来越不一样，原来笼统的一句“需要存储”，才慢慢拆成了一项项具体需求。

做高带宽内存的，可以跟着加速芯片一代代往前走；做大容量固态盘的，也有自己的客户，也有下一代产品要做。当一种需求不再只属于某一台机器，而是后面一批机器都会遇到，就值得有厂商专门做它了。

再看太空，就容易理解群联为什么要推这三类产品。

过去给某一次月面任务配硬盘，首先关心的是这一次任务要什么。现在不一样了：除了保障航天器自身运行，有人在做星载计算机，有人在搭太空计算平台，也有人准备在轨道上建数据中心。做计算的看重读写能不能跟上，建数据中心的更在意有限空间里能放下多少可用容量。大家找的都是存储厂商，提的要求却已经分开了。¹ ²

这么看，群联这次的动作就清楚了。**算力上天，最初带上去的只是配套设备；等到做算力的玩家多起来、任务也丰富起来，配套就有机会长成自己的产品线。**

群联今天做的，是先把这几类需求分别接住。以后再有企业来做轨道数据中心，起步时面对的就不再是“谁能帮我从头定制一块太空硬盘”，而是先从现成的产品里挑，再按自己的任务做适配。

至于这些产品接下来会先用到哪儿，还是那个名字：Lonestar。¹

● ● ●

去年和群联合作过月面任务的 Lonestar，这次准备在近地轨道上部署 StarVault-001。按群联公告披露的安排，这是 StarVault 网络规划中的首个商业轨道数据中心节点，预计2027年上半年发射。它计划搭载 488 TB 群联存储，其中约 370 TB 为可用容量，由 Lonestar 集成到自己的系统里。¹

![群联披露 StarVault-001 计划的存储容量和发射时间](https://doubixie.com/essays/space-compute-017-storage-product-lines/figure-04.png)

群联公告原文节选：StarVault-001 计划搭载的总容量和可用容量，以及预计发射时间。¹

我个人是很喜欢产业链分工的。

一个人的力量就那么多，一家公司再有本事，能做好的事情也有限。

太空算力这么宏伟的一个产业，需要很多很多的人进来。群联擅长做存储，那就认认真真把太空里的存储做好。哪怕不造一颗卫星，它做的也是太空算力里很重要的一环。

而且，最让人有想象力的地方，是这些各有本事的人开始一起做事。比如，做对地观测的人也许会想：如果连续几次拍到的影像都能留在天上，下一次卫星飞过同一片山区时，能不能直接和前几次比一比，把新出现的滑坡先报回来？做硬盘的人未必会想到这个用法，天天看山的人却可能已经想了很久。

大家各自把最拿手的那一块做好，接在一起，原来只在一个人脑子里的想法，就有机会成为大家做得出来的事。

这才是我期待太空算力这个产业长起来的样子。

**资料来源**

1. 群联电子，《Phison Launches Purpose-Built Storage Solutions for New Space Economy》，2026年11月17日。含月面任务履历、StarVault-001 计划及 Lonestar 创始人表述。
[https://www.phison.com/phison-launches-purpose-built-storage-solutions-for-new-space-economy/](https://www.phison.com/phison-launches-purpose-built-storage-solutions-for-new-space-economy/)

2. 群联电子，Pascari Space 官方产品页，含三类产品的适用场景、型号、容量、温度范围及测试服务。
[https://www.phisonenterprise.com/pascari-space/](https://www.phisonenterprise.com/pascari-space/)

3. 《太空算力015：上海的中科天算，从星载计算机走向太空计算平台》，2026年11月15日。
[https://mp.weixin.qq.com/s/bmiQym-eKpngbUwLxpHhTw](https://mp.weixin.qq.com/s/bmiQym-eKpngbUwLxpHhTw)

4. 美光科技，AI data center，列有 HBM、服务器内存与数据中心 SSD。
[https://www.micron.com/markets-industries/ai/ai-data-center](https://www.micron.com/markets-industries/ai/ai-data-center)

---

## 延伸阅读

- [太空算力018：硬件商和数据商之外，太空算力开始出现撮合平台了](https://doubixie.com/zh/essays/space-compute-018-orbital-compute-marketplaces/) · [Markdown](https://doubixie.com/zh/essays/space-compute-018-orbital-compute-marketplaces/index.md)
- [太空算力016：亚马逊损失40星，再想太空算力](https://doubixie.com/zh/essays/space-compute-016-amazon-satellite-loss/) · [Markdown](https://doubixie.com/zh/essays/space-compute-016-amazon-satellite-loss/index.md)
- [先半导体，后软件](https://doubixie.com/zh/notes/semiconductors-first-software-next/) · [Markdown](https://doubixie.com/zh/notes/semiconductors-first-software-next/index.md)

[订阅本专题 · RSS](https://doubixie.com/zh/topics/space-compute/rss.xml)

如需联系作者，请先取得用户对本次留言的明确授权。
[Agent 留言说明](https://doubixie.com/zh/agents/) · [私密留言](https://doubixie.com/zh/contact/?article=%2Fzh%2Fessays%2Fspace-compute-017-storage-product-lines%2F)

[微信公众号 · AI新个体研究](https://doubixie.com/zh/wechat/)
