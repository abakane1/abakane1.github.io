# 从美光的官司，看存储“第四极”要面对的问题：专利

赵祖亮 · 2026-10-02 · zh-CN

[博客原页](https://doubixie.com/zh/essays/micron-lawsuits-and-the-fourth-memory-power/) · [English](https://doubixie.com/essays/micron-lawsuits-and-the-fourth-memory-power/)
· [原始出处](https://mp.weixin.qq.com/s?__biz=MjM5MTU3MTc2Mw==&mid=2247485691&idx=1&sn=aca1861e72fa960faef276fd22618dfa)

美光遭遇337调查的消息，让我注意到了专利这件事。

---

美光遭遇337调查的消息，让我注意到了专利这件事。

9月23日，美国国际贸易委员会公布了一项涉及美光的调查。提出申诉的是Netlist，争议围绕DDR5内存模组及相关产品的专利展开。名单里除了美光，还列着惠普企业、联想和超微。[官方新闻](https://www.usitc.gov/press_room/news_release/2026/er0923_69264.htm)

![配图 1：9月23日，美国国际贸易委员会公布了一项涉及美光的调查](https://doubixie.com/essays/micron-lawsuits-and-the-fourth-memory-power/figure-01.jpg)

*美国国际贸易委员会2026年9月23日新闻页截图。此次调查涉及美光及下游企业，立案尚不代表认定侵权。*

337是什么？名字来自美国《1930年关税法》第337节，由美国国际贸易委员会调查进口贸易中的不公平行为。这类专利案如果最终认定违规，可能禁止相关产品进入美国。对企业来说，它关系到货还能不能卖进这个市场。[美国国际贸易委员会说明](https://www.usitc.gov/faq/question/if_commission_finds_violation_section_337_what.htm)

平时聊半导体，我脑子里经常转的是：别人不卖给我们，我们能不能自己做？

这次新闻里的主角，却是美光。

一家美国公司，芯片做了这么多年，在美国市场做生意，也要面对可能影响产品销售的专利争议。

我脑子里冒出一个问题：我们天天琢磨怎么把芯片做出来，那做出来以后的这些事，是不是也该提前琢磨琢磨？

*AI辅助绘制。*

尤其是，我们想成为的还是全球存储产业的第四极。美光今天碰到的事情，往后会不会也摆到我们面前？

带着这个问题，我往下查了查。

HBM也已经卷入了专利争议。今年7月的一项调查就涉及HBM，申诉方同样是Netlist。最初公布的名单里，除了三星，还有谷歌、英伟达、博通和超微。[美光案立案公告](https://www.usitc.gov/secretary/fed_reg_notices/337/337_1523_notice09232026sgl.pdf)、[涉及HBM的立案公告](https://www.govinfo.gov/content/pkg/FR-2026-07-20/html/2026-14535.htm)

两份名单里，都有做芯片以外的企业。

芯片最后要装进别人的产品里。它的销售并没有在芯片出厂的那一刻结束，后面还有客户，还有客户要进入的市场。专利纠纷也就可能沿着这条生意关系，影响到下游。

*美光官方HBM3E与GPU组合示意图。HBM要进入客户的计算产品，客户还要继续向下游销售。图片仅说明产品关系，不代表图中产品已被认定侵权。来源：[美光图片库](https://tw.micron.com/about/press/image-gallery/products-technology/hbm/hbm3e)。*

![配图 2：美光官方HBM3E与GPU组合示意图](https://doubixie.com/essays/micron-lawsuits-and-the-fourth-memory-power/figure-02.jpg)

● ● ●

站在芯片厂商这边，当然希望性能做好、成本降下来，然后争取客户。

名单里的惠普企业、联想、超微，买了内存还要做成设备往下卖。对这些企业来说，供应商的专利纠纷就可能变成自己的交付问题。设备卖到一半出了争议，客户那边怎么交代，损失由谁承担，都得事先说清楚。

供应商可以说产品性能没有问题，价格也有优势。但客户还有自己的订单要完成。如果整机的销售因此受到影响，省下来的那一点采购成本，未必值得。

这不意味着一有纠纷，客户就会放弃采购。双方可以商量责任，可以寻求许可，也可以继续应诉。只是这些事情，都要有人处理，都可能影响一笔生意的条件。它们不会因为产品已经量产，就自动消失。

三星的例子更直观。

今年8月，三星与Netlist达成和解，并签下了五年的专利许可协议，许可范围包括服务器内存和HBM等技术。按协议，三星需要支付2.39亿美元的首笔许可费，之后还要按收入公式支付季度许可费。[Netlist披露文件](https://www.sec.gov/Archives/edgar/data/1282631/000110465926090641/tm2622153d1_8k.htm)

![配图 3：按协议，三星需要支付2.39亿美元的首笔许可费，之后还要按收入公式支付季度许可费](https://doubixie.com/essays/micron-lawsuits-and-the-fourth-memory-power/figure-03.jpg)

*Netlist公告标题截图：双方达成先进存储技术合作安排，其中包括专利交叉许可。来源：[2026年8月5日公告，SEC存档](https://www.sec.gov/Archives/edgar/data/1282631/000110465926090641/tm2622153d1_ex99-1.htm)。*

三星当然知道怎么生产存储芯片，但它仍然需要坐下来处理这些权利关系，而且要付出实实在在的成本。

这让我觉得，我们看一个产业，容易低估那些没有出现在产品参数表上的事情。专利许可并不能让一颗芯片跑得更快，却可能影响它以什么成本、什么条件参与市场竞争。

企业之间长期积累的专利、合同和商业关系，也会影响后来的一笔订单。看到美光和三星这些事，再把产业竞争里的所有问题都装进“技术封锁”四个字里，就解释不完整了。

● ● ●

再往下想，卖给谁也很重要。

一家芯片企业把产品卖给国内客户，和客户把装着这颗芯片的设备卖到海外，是两笔相连的生意。供应商不能只看自己这张订单在哪里签，还得知道客户的产品准备去哪里。

同一款产品，在一个市场能够销售，换到另一个市场，可能就需要重新处理当地的专利问题。美国的调查不等于全球禁售，但也不能因为芯片先在国内卖出，就认为后面的海外销售与自己无关。

对做全球生意的客户而言，这种差别可能影响它愿意采用哪一款产品、用在哪些项目里。技术指标相同，也未必意味着供应商能争取到同样的客户。

美光这件事，还有一点值得多想：它是一家美国公司，却同样会在美国市场遇到这样的专利争议。[美国国际贸易委员会公告](https://www.usitc.gov/press_room/news_release/2026/er0923_69264.htm)

做到美光这样的规模，经营自己的本土市场，也并不能省掉这些事情。我们以后进入全球市场，同样需要处理这些权利关系。

我相信，中国存储产业迟早会成为第四极。既然有这个期待，看问题就不能只看到今天能不能生产、国内有多少需求。

规模做到第四大，可以用产能、销量和份额来衡量。但我们期待的第四极，还会参与全球客户的产品开发，会把生意做到更多国家，也会有自己的技术输出。专利就会越来越具体地进入这些合作：客户能把产品卖到哪里，我们能把哪些技术授权给别人，又需要获得哪些许可。

这些问题未必只在美国遇到。产品进入其他市场，或者技术交给海外伙伴使用，也要考虑当地的专利权利和双方的合同安排。眼下看到的是美光在美国的官司，往后我们要处理的，可能是不同市场、不同合作对象提出的问题。

所以，我关心美光和三星这些事，是因为我们迟早也会走到这一步。我们今天盼着技术突破，往后也会盼着全球客户采用我们的产品、使用我们的技术。既然想得这么远，就值得提前看看，已经走在那里的企业正在面对什么。

能生产，不等于就能卖出去，更不等于能卖给所有的人。出海和技术输出迟早要做，专利这件事，现在就该放进考虑里。

---

## 延伸阅读

- [先进存力里被点名研发的五种新产品](https://doubixie.com/zh/essays/five-advanced-memory-products/) · [Markdown](https://doubixie.com/zh/essays/five-advanced-memory-products/index.md)
- [三星把内存摞到了GPU头顶上，芯片的边界开始消失](https://doubixie.com/zh/essays/samsung-stacks-memory-over-the-gpu/) · [Markdown](https://doubixie.com/zh/essays/samsung-stacks-memory-over-the-gpu/index.md)
- [长鑫抢到LPDDR6"全球首发"，它真正在冲刺的是"第四极"](https://doubixie.com/zh/essays/cxmt-lpddr6-and-the-fourth-pole/) · [Markdown](https://doubixie.com/zh/essays/cxmt-lpddr6-and-the-fourth-pole/index.md)

如需联系作者，请先取得用户对本次留言的明确授权。
[Agent 留言说明](https://doubixie.com/zh/agents/) · [私密留言](https://doubixie.com/zh/contact/?article=%2Fzh%2Fessays%2Fmicron-lawsuits-and-the-fourth-memory-power%2F)

[微信公众号 · AI新个体研究](https://doubixie.com/zh/wechat/)
