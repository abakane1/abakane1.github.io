# 三星把内存摞到了GPU头顶上，芯片的边界开始消失

赵祖亮 · 2026-09-05 · zh-CN

[博客原页](https://doubixie.com/zh/essays/samsung-stacks-memory-over-the-gpu/) · [English](https://doubixie.com/essays/samsung-stacks-memory-over-the-gpu/)
· [原始出处](https://mp.weixin.qq.com/s?__biz=MjM5MTU3MTc2Mw==&mid=2247485445&idx=1&sn=ad63aa0037806202b6f12b56aa40e66a)

往GPU的头顶上摞东西，可能会彻底改变存储厂在产业链里的位置。

---

> [原文链接](https://mp.weixin.qq.com/s/9oYBcXt8pkH8T9AU4BF04A)

---

（以下是正文）

往GPU的头顶上摞东西，可能会彻底改变存储厂在产业链里的位置。

在我们已经熟悉的AI芯片里，HBM和计算芯片（xPU）是并排摆放的。内存的演进主线是：在同样的PCB面积上，通过2.5D、3D封装等立体化手段，在**"计算芯片的旁边"**尽可能多地叠出层数和容量，多塞"一口"是一口。内存负责得越多，计算越流畅，这套分工是过去十几年存储和逻辑阵营相互成就的基本盘。

![配图 1：在我们已经熟悉的AI芯片里，HBM和计算芯片（xPU）是并排摆放的](https://doubixie.com/essays/samsung-stacks-memory-over-the-gpu/figure-01.jpg)

图1｜今天的"并排"格局，大家同吃一碗饭，说话都客气。来源：TrendForce

但三星在Flash Memory Summit 2026（2026年8月4日-6日）上发布了一个概念方案：**zHBM**，堆叠的位置变了。不再往计算芯片的"旁边"塞内存，而是直接将内存**沿Z轴堆叠在xPU的正上方**[1]。三星同时发布了NAND侧的"zNAND-O"方案，思路与之类似[1]。以下以zHBM为例。

![配图 2：不再往计算芯片的"旁边"塞内存，而是直接将内存沿Z轴堆叠在xPU的正上方1](https://doubixie.com/essays/samsung-stacks-memory-over-the-gpu/figure-02.png)

图2｜内存的"新座位"。从并排到骑到头顶，只是示意图（我自己重绘的，比例经不起推敲，只看意思）。来源：三星FMS 2026官方资料

"芯片：我以为你是想我做同桌，没想到你竟然想骑到头上。"

（[萌娘百科]：兄弟，你好香。）

**一、为什么要往上摞？**

在"并排"格局下，HBM的性能抬升要靠两边同时进步：xPU接口按照英伟达、AMD们的下一代规格做适配，HBM自己按照内存厂的时间表堆叠、扩容。三星说，大约以3年为一代[2]。

用官方的说法，zHBM把接口的距离缩短到微米级，减少接口物理资源占用、提升数据传输效率[2]。同时三星展示了效果预估，以HBM5为基准，性能提升大约4—8倍，能效约3倍，热阻降低超过50%[2]。

图3｜看前景的zHBM模型：内存在上，计算芯片xPU在下。这是展会概念模型。来源：三星FMS 2026官方资料

有一说一，这只是概念方案，连产品定义都还没有。而且基准其实相当遥远：三星2026年量产的是HBM4，HBM4E大约在2027年，HBM5大约要到2028年[3]——而zHBM更远，是给2029年以后准备的[2]。字面意思上的"画饼"。

![配图 3：有一说一，这只是概念方案，连产品定义都还没有](https://doubixie.com/essays/samsung-stacks-memory-over-the-gpu/figure-03.png)

**二、摞上去以后，就更难各管各的了**

三星的发布材料里有一句话："内存和计算芯片的协同设计（co-design）"[2]。我认为这句话才是这个概念方案的重点。摞上去以后，如果继续各管各的，就太浪费头顶这块"新土地"了。

想象一下，内存在楼上，计算在楼下。内存怕热，楼下的计算芯片却是整个系统里的"火炉"，这栋"小楼"的散热就必须作为一个整体来设计；带宽要拉满，就必须以两家的深度融合为前提，内存的die、接口、供电都要根据xPU的具体形状来定制。牵扯这么多，慢慢地，三星们和英伟达们就不能只做"供应商和客户"了，而要变成"共同开发"的关系。就像SK海力士和台积电在2024年就开始整合HBM与逻辑制程的整合包装服务[4]，都是一个台阶一个台阶往上走。

在"并排"时代，内存厂的定价能力其实有限，只能"尽力适配"计算阵营的下一代接口规格，哪怕那个规格并不是自己定的。主动权和定价权，在别人手里。

而在"骑头"时代，内存厂能参与的东西变多了。从接口到封装到散热，多一层物理接触，就多一点参与分工的机会，也多一份话语权的筹码。每一个新的分工机会，都可能带来一段新的利润，从而改变存储厂在产业链里的位置。

**三、存储厂能多参与什么？**

![配图 4：而在"骑头"时代，内存厂能参与的东西变多了](https://doubixie.com/essays/samsung-stacks-memory-over-the-gpu/figure-04.jpg)

具体一点说，所谓"参与更多"，我认为有两个维度。

第一个是**定制化的价值**。在"并排"时代，HBM的定制化相对有限，规格基本跟着JEDEC标准和计算阵营的接口走，可发挥的空间不大。而在"骑头"时代，内存die的设计、接口的物理形态、供电和散热的整体方案，都需要跟xPU深度协同设计。这时候存储厂的工艺能力、设计能力、甚至对系统的理解，都会直接反映到最终产品的性能上。**定制化的价值，在于"时间"和"配合方式"**。共同开发的时间，验证过的配合方式，都会成为客户换不掉你的理由。

第二个是**绑定后的位置**。如果这种深度绑定一旦形成，"换供应商"就不再是商务谈判里的一句话，而是牵一发动全身的系统重设计。对存储厂来说，这是梦寐以求的护城河：客户离不开，订单稳定，议价能力显著提升。

当然，这里有两个修正：第一，绑定是双向的。xPU厂商同样会深度绑定内存厂，深度协同意味着两家命运绑定，一荣俱荣，一损俱损。第二，**参与更多，未必等于多拿利润**。新的分工蛋糕怎么切，还是要看双方的话语权，看谁更离不开谁。存储厂拿到了参与分配的"资格"，但分配比例，依然要在谈判桌上谈出来。

**四、结语：边界在变，分工没定下来**

zHBM还是个概念方案，它甚至没有产品定义。在通往它的路上，要过散热关、良率关、成本关，还要过"账要能算得过来"这一关——它承诺的性能提升，要能以真实产品交付，而不是只出现在展会的概念模型里。

但这不影响我们理解它。zHBM代表的方向是：**芯片的边界在变**。内存和计算的边界，从"标准接口"变成"共同开发"，再变成"长在一起"。从并排到堆叠，位置的变化，终将带来分工的变化，而分工的变化，往往意味着利润分配的变化。

芯片的江湖里，谁也不是生来就是链主。当年存储厂跟着别人定的规格走，如今也想在别人的头顶上，给自己摞出一个新位置。

没有不想当将军的士兵不是好士兵，同理，没有不想当链主的供应商不是好供应商。三星们的尝试，就是这句玩笑话的现实版本。

（个人研究记录，不构成投资建议。数据核对由AI协助完成，来源如下。）

[1] Samsung Newsroom, "Samsung Unveils Next-Gen HBM and NAND Innovations at FMS 2026", news.samsung.com, 2026-08-04
[2] Samsung Semiconductor Official Blog, "The Evolution of AI-Era Memory", semiconductor.samsung.com, 2026-08
[3] Samsung Electronics, "HBM Roadmap and Production Schedule (Investor / Analyst Briefing)", 2026-07
[4] SK hynix Newsroom, "SK hynix and TSMC to Strengthen Collaboration on AI Chips and HBM", news.skhynix.com, 2024-04

---

## 延伸阅读

- [从美光的官司，看存储“第四极”要面对的问题：专利](https://doubixie.com/zh/essays/micron-lawsuits-and-the-fourth-memory-power/) · [Markdown](https://doubixie.com/zh/essays/micron-lawsuits-and-the-fourth-memory-power/index.md)
- [先进存力里被点名研发的五种新产品](https://doubixie.com/zh/essays/five-advanced-memory-products/) · [Markdown](https://doubixie.com/zh/essays/five-advanced-memory-products/index.md)
- [长鑫抢到LPDDR6"全球首发"，它真正在冲刺的是"第四极"](https://doubixie.com/zh/essays/cxmt-lpddr6-and-the-fourth-pole/) · [Markdown](https://doubixie.com/zh/essays/cxmt-lpddr6-and-the-fourth-pole/index.md)

如需联系作者，请先取得用户对本次留言的明确授权。
[Agent 留言说明](https://doubixie.com/zh/agents/) · [私密留言](https://doubixie.com/zh/contact/?article=%2Fzh%2Fessays%2Fsamsung-stacks-memory-over-the-gpu%2F)

[微信公众号 · AI新个体研究](https://doubixie.com/zh/wechat/)
