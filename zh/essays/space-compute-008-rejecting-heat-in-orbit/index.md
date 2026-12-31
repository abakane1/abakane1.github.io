# 太空算力008：把芯片上的热搬走，只完成了散热的一半

赵祖亮 · 2026-10-11 · zh-CN

[博客原页](https://doubixie.com/zh/essays/space-compute-008-rejecting-heat-in-orbit/) · [English](https://doubixie.com/essays/space-compute-008-rejecting-heat-in-orbit/)
· [原始出处](https://mp.weixin.qq.com/s/VXEbP8j6C-tsGy_T-33Nbw)
· [专题导读](https://doubixie.com/zh/topics/space-compute/)

热管能把热从芯片传到卫星的另一处，热仍在星上。地面机房可以用流动的空气把热带走，卫星外面却是真空，最后要靠辐射板向外辐射能量。判断设备能持续跑多久，要看整条散热路径。

---

你好，我是赵祖亮。

在太空算力领域，散热是个麻烦事。但具体麻烦在哪里，还真没有具体研究过。

Google这次把TPU送上太空，刚好给了我观察的小切口。

10月1日，Google与Planet合作的原型星随SpaceX的Transporter-18任务入轨。Google确认，已经与卫星建立联系，卫星运行符合预期。[1]

图1｜Suncatcher原型星在Planet实验室中的实物照片，非在轨拍摄。图源：Planet Labs PBC，经NPR报道提供。

![配图 1：图1｜Suncatcher原型星在Planet实验室中的实物照片，非在轨拍摄](https://doubixie.com/essays/space-compute-008-rejecting-heat-in-orbit/figure-01.jpg)

NPR的报道提到，星上带了四颗TPU，计划用Gemma模型回答简单问题，**每次运行约15分钟，受到热管理限制。**[2]

这个细节引起了我的注意：为什么还要停下来，而且是热管理限制？

● ● ●

## 一、从最简单的说起，热怎么散？

先从电脑说起。

芯片工作时会发热，导热材料把热传出去，经过热管和散热器，再由风扇把热带进周围空气。

数据中心也是如此：热空气、冷却水、空调和室外换热设备接力，把热排到机房外部环境。

所以，散热这件事有两个环节：把热从芯片上搬走，再把热排出整个系统。

**热离开芯片，只完成了前面的搬运。**

图2｜地面与太空散热路径的简化对照。AI辅助绘制，原理示意；实际设备的中间环节会有差别。

题目里的"一半"，说的就是这两个环节，不是热量或难度各占50%。

![配图 2：图2｜地面与太空散热路径的简化对照](https://doubixie.com/essays/space-compute-008-rejecting-heat-in-orbit/figure-02.png)

聪明的你，肯定就意识到了。

在地面上，最后总有周围的环境接手。

到了太空，问题就出在这里，真空怎么办。

● ● ●

## 二、三种传热方式，到了太空还能用哪种？

热从一个地方传到另一个地方，基本有三种方式：导热、对流和辐射。

**第一种，导热：热沿着接触的材料传过去。**

金属勺放进热汤里，过一会儿，露在外面的勺柄也会变热。热沿着金属，从较热的一端传到了较冷的一端。

芯片的热通过导热材料传到金属底板，也是这个道理。

图3｜导热示意。AI辅助绘制；箭头表示热量传递，不表示材料流动。

![热量经接触面传递，箭头标出热流方向](https://doubixie.com/essays/space-compute-008-rejecting-heat-in-orbit/figure-03.png)

到了太空，导热仍然能用。只要材料相连，热就能从芯片传到卫星的其他部件。但卫星外面是真空，没有一条相连的材料，替它把热导到外部环境。

**第二种，对流：空气或液体流动，把热带走。**

电脑风扇吹动空气，空气流过散热器，接走热量，再流向周围。冷却水流经发热设备，把热带到别处，也是在利用流体搬热。

图4｜以风扇散热为例说明对流。AI辅助绘制；卫星内部若有空气或液体，仍可利用流动搬热。

问题在最后一棒：卫星外面没有空气，也没有周围的水。因此，不能靠一台风扇，把热吹进外部真空。

**第三种，辐射：以电磁波的形式，把能量发出去。**

![配图 4：问题在最后一棒：卫星外面没有空气，也没有周围的水](https://doubixie.com/essays/space-compute-008-rejecting-heat-in-orbit/figure-04.png)

太阳的能量能够穿过真空到达地球，就是通过辐射。卫星上的辐射板则向外发出红外光，把热排出去。

图5｜辐射示意。AI辅助绘制；红外光不可见，波线仅用于说明传能方向。

这条路不需要空气，也不需要接触外界物体，能够穿过真空。

所以，卫星内部仍然可以用导热、液体循环等办法搬热；最后向太空持续排热，主要靠辐射。[4]

Google公开介绍的方案，就包括热管和辐射器的组合。[3]

热管是密封的，里面装着少量液体。靠近热源的一端，液体受热蒸发；蒸气到了较冷的一端，凝结成液体，把热释放出来。液体再沿管内的毛细结构回到热端，继续循环。[4]

![配图 5：热管是密封的，里面装着少量液体](https://doubixie.com/essays/space-compute-008-rejecting-heat-in-orbit/figure-05.png)

它把材料导热、液体蒸发和凝结等过程接在一起，将热送到辐射板。里面的液体是循环使用的，并不向太空排出去。

图6｜FlexCool微型热管实物。它帮助理解热管的形态，不代表Google原型星采用这一产品。图源：Redwire Space，NASA热控资料图7.9。

图7｜Q-Rad可展开辐射器技术示例，非Google原型星部件。左图英文依次标出辐射板、柔性铰链与安装结构。图源：Redwire Space，NASA热控资料图7.7。

真空里没有冷空气贴着设备，把热带走。卫星还会吸收太阳光，以及来自地球的反光和红外辐射。它得靠自己的表面，把内部产生的热排出去。[4]

**热管负责把热送到出口，辐射板负责把热排出去。**

● ● ●

## 三、为什么散热板很大？

热到了辐射板上，还没有离开卫星。它得通过板子的表面，一点点向外辐射出去。

能排多快，和这块表面有多大有关。

在相同温度、材料和外部条件下，面积增加一倍，向外排热的能力也大约增加一倍。想排掉更多的热，就需要更大的表面。

算一个简单的例子。

假设一块辐射面温度约27℃，很善于向外辐射，充分面向冷空间，也暂不考虑太阳和地球带来的吸热。按热辐射定律计算，一平方米向外排热的功率约为413瓦。[5]

如果要持续排掉1000瓦废热，单面排热就需要约2.4平方米。

大致是一张长2米、宽1.2米的桌面。

图8｜室温附近的理想面积算例，非Google原型星参数。AI辅助绘制。图中面积指单面有效辐射面积；芯片未按比例绘制。

这里的差别就很直观了：芯片可以在很小的地方，集中产生大量热；要把这些热排到太空，却得摊到大得多的表面上。

当然，板子热一点，排热会更快。但在热管这样的被动热路里，热要从较热的芯片流向较冷的辐射板。板子的温度不能随便往上加，还得顾着芯片允许的工作温度。

那就把板子做大一些。

可是板子本身有重量，把热送到各处的热管有重量，支撑、固定它们的结构也有重量。需要折叠着发射、到了太空再展开的，还得有相应的机构。

图9｜面积背后的硬件。AI辅助绘制，分层仅为解释，真实部件通常紧密集成；非Google原型星结构图。

这些东西，都要一起运上去。

[太空算力007：SpaceX的星舰入轨，为什么重要](https://mp.weixin.qq.com/s?__biz=MjM5MTU3MTc2Mw==&mid=2247485650&idx=1&sn=e5e4bfa7f5b61c004f246c172d895f07&scene=21#wechat_redirect)，在这里又接上了。给卫星增加计算能力时，也得安排新增的热量怎样排出去。散热器会占据空间、增加重量，影响整颗卫星的设计。

![配图 6：给卫星增加计算能力时，也得安排新增的热量怎样排出去](https://doubixie.com/essays/space-compute-008-rejecting-heat-in-orbit/figure-08.png)

太阳能板需要面向阳光，辐射面又要尽量少吸热。它们怎么摆，也得一起考虑。[4]

所以，太空数据中心要运上去的，远不止芯片。

● ● ●

## 四、再看那15分钟

现在回头看Google的试验安排，就好理解一些了。

可以借浴缸打个比方：芯片产生热，就像不断往浴缸里加水；辐射板向外排热，就像从排水口放水。

![配图 7：可以借浴缸打个比方：芯片产生热，就像不断往浴缸里加水](https://doubixie.com/essays/space-compute-008-rejecting-heat-in-orbit/figure-09.png)

进水比排水快，水位就会上升。同样，如果产生的热比排出去的多，多出的部分就会积存，设备逐渐升温。暂停计算，减少新增热量，辐射板还在继续排热，温度才有机会降下来。

这个比喻解释的是运行和冷却为什么需要配合。Google原型星的具体温度变化和冷却时间，仍要看在轨数据。

NPR报道的"15分钟"，是受到热管理限制的试验运行安排，还不能当作已经公布的在轨实测极限。[2]

Google说，冷却系统已在模拟太空热环境和真空条件的舱内测试过。接下来要看它到了太空究竟怎样工作，再根据结果改进设计。[3]

图10｜原型星的热真空测试照片。图源：Google，经NPR报道提供。

把芯片送上去，是开始。它能在怎样的负载下运行、温度如何变化、能持续多久，才会逐步告诉我们，这套散热设计能支撑多少计算。

● ● ●

## 写在最后

一颗原型星，让一个遥远的设想，变成了可以在轨道上继续观察、验证和改进的设备。

这只是太空算力向前走的一小步。但是至少，已经又往前面走了一步。

从一颗芯片，到一根热管，再到一块辐射板，每个环节都得想清楚、做出来，还要接在一起接受真实环境的检验。

这些技术，真的让人赞叹。

● ● ●

参考来源与事实边界（公开信息截至2026年10月8日，资料由AI协助整理）：

[1] Google，2026年10月1日，Our Project Suncatcher prototype satellite is in orbit（https://blog.google/innovation-and-ai/models-and-research/google-research/project-suncatcher-prototype/ ）。确认原型星入轨、建立联系、卫星运行符合预期；这一表述不等于公开确认TPU持续计算性能。

![配图 8：确认原型星入轨、建立联系、卫星运行符合预期](https://doubixie.com/essays/space-compute-008-rejecting-heat-in-orbit/figure-10.jpg)

[2] NPR，John Ruwitch、Geoff Brumfiel，2026年10月1日，Google launches Project Suncatcher, a step towards AI data centers in space（https://www.nprillinois.org/2026-10-01/google-launches-project-suncatcher-a-step-towards-ai-data-centers-in-space ）。四颗TPU、Gemma与约15分钟运行安排来自该报道，不是公开遥测结果。10月2日勘误指出，当前原型星使用电池，先前关于太阳同步轨道及无需电池的描述有误；近乎持续日照的方案属于未来卫星设计。

[3] Google，2026年9月24日，Behind Project Suncatcher, our moonshot to put AI in space（https://blog.google/innovation-and-ai/models-and-research/google-research/google-project-suncatcher-facts/ ）。热管与辐射器、热真空测试及后续在轨验证据此；本文不把一般热控示意图视为Google原型星已披露的完整结构。

[4] NASA，State-of-the-Art of Small Spacecraft Technology — 7.0 Thermal Control（https://www.nasa.gov/smallsat-institute/sst-soa/thermal-control/ ），第7.1、7.2.1、7.2.7、7.2.8节。真空中的传热、热平衡、辐射器、传统热管原理和图片据此。图6、图7由NASA收录，图片署名Redwire Space；两图是技术示例。

[5] 本文物理算例采用斯特凡—玻尔兹曼定律：发射率0.9、温度300 K、单面有效辐射、忽略外界吸热，排热功率约413.37 W/m²；1000÷413.37≈2.42 m²。2米×1.2米是取整后的尺寸参照，不是Google设备尺寸，也不代表实际设计所需面积。

---

## 延伸阅读

- [太空算力009：SpaceX想把通信这门生意做到哪一步？](https://doubixie.com/zh/essays/space-compute-009-spacex-communications/) · [Markdown](https://doubixie.com/zh/essays/space-compute-009-spacex-communications/index.md)
- [太空算力007：SpaceX的星舰入轨，为什么重要](https://doubixie.com/zh/essays/space-compute-007-why-starship-reaching-orbit-matters/) · [Markdown](https://doubixie.com/zh/essays/space-compute-007-why-starship-reaching-orbit-matters/index.md)
- [太空算力003: SpaceX上市背后的产业链机会](https://doubixie.com/zh/notes/space-compute-003-opportunities-behind-spacexs-listing/) · [Markdown](https://doubixie.com/zh/notes/space-compute-003-opportunities-behind-spacexs-listing/index.md)

[订阅本专题 · RSS](https://doubixie.com/zh/topics/space-compute/rss.xml)

如需联系作者，请先取得用户对本次留言的明确授权。
[Agent 留言说明](https://doubixie.com/zh/agents/) · [私密留言](https://doubixie.com/zh/contact/?article=%2Fzh%2Fessays%2Fspace-compute-008-rejecting-heat-in-orbit%2F)

[微信公众号 · AI新个体研究](https://doubixie.com/zh/wechat/)
