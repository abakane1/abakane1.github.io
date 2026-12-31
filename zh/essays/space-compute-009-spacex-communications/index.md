# 太空算力009：SpaceX想把通信这门生意做到哪一步？

赵祖亮 · 2026-10-16 · zh-CN

[博客原页](https://doubixie.com/zh/essays/space-compute-009-spacex-communications/) · [English](https://doubixie.com/essays/space-compute-009-spacex-communications/)
· [原始出处](https://mp.weixin.qq.com/s/DJovzwkv66wNIsA_7ZF5qQ)
· [专题导读](https://doubixie.com/zh/topics/space-compute/)

SpaceX除了发射火箭，还有一门重要的生意，叫星链，也就是它的卫星通信服务。

---

你好，我是赵祖亮。

SpaceX除了发射火箭，还有一门重要的生意，叫星链，也就是它的卫星通信服务。

公司2026年第二季度的财报显示，星链所在的通信业务，是三个业务板块中唯一实现营业盈利的一块。[1]

这也很好理解：把卫星送上天，组成网络，再向用户提供通信服务。用户用它上网，公司收取费用。

星链已经在不少地方用起来了。俄乌战争期间，乌克兰的军方、企业和民众都在借助星链的专用设备维持通信。[2]

不过，这里有个容易混在一起的事情。

**通过星链上网，和普通手机直接连接星链卫星，是两种不同的连接方式。**

● ● ●

## 一、手机能上网，靠的是什么？

先看通常的星链上网服务，也就是它的卫星宽带。

用户要有一套专用设备。最显眼的是放在室外、朝向天空的平板天线，也就是星链终端。它和卫星收发信号，再通过路由器，把网络提供给手机、电脑。路由器就是家里提供Wi-Fi的那类设备。[3]

![星链Standard套装官方设备图](https://doubixie.com/essays/space-compute-009-spacex-communications/figure-01.jpg)

图1｜星链的一款标准设备套装（Standard）。平板天线连接卫星，路由器给手机、电脑提供网络。不同产品的配置会有差别。图源：Starlink（星链）产品规格页。

连上这个网络以后，手机就可以像平常连Wi-Fi一样，使用微信、浏览网页、看视频。

但此时，手机连接的是身边的路由器。真正与天上的卫星通信的，是外面那块专用终端。

它有专门的天线、电源和通信部件。

很麻烦。

那能不能再往前走一步：不另外带一套星链终端，直接拿普通手机连接卫星？

这就是星链后来推进的手机直连业务。

![手机用上星链的两种连接方式](https://doubixie.com/essays/space-compute-009-spacex-communications/figure-02.jpg)

图2｜两种用户端连接方式。AI辅助绘制，路径示意；其他通信环节省略。手机直连需要相应卫星、兼容设备和当地已开通的服务，不代表与专用终端宽带具有相同速度和功能。

● ● ●

## 二、原来，这件事是和运营商一起做的

2022年8月，SpaceX和T-Mobile宣布合作。T-Mobile是一家美国手机运营商，做的就是我们向中国移动、中国电信买手机套餐时接触的那类生意：给用户提供手机通信服务。

双方合作的目标：当地面手机网络没有信号时，让口袋里的手机也能通过卫星联系外界。[4]

平常接收手机信号的，是地面的通信设备，也就是基站。到了偏远地区，附近没有基站，手机就可能连不上。

星链给一些卫星装上了能够与手机通信的设备，相当于把接收手机信号的基站搬到了天上。手机直连有专门的技术要求，并非原来提供宽带的卫星都能直接接手机。[5]

不过，卫星能接手机，还需要运营商参与。

手机里的声音、文字和图片，要变成无线信号传出去。无线信号有不同的频率，就像收音机调到不同的频率，可以收听不同电台。

手机通信也会使用特定的频率。这里说的“频谱”，可以先理解为通信所使用的一段段频率；其中的一段，就叫“频段”。

如果大家不协调，各自在同一个地方随意使用，就容易相互干扰。所以要规定谁能在哪里使用哪些频段，运营商需要取得相应的许可。

在这项合作里，SpaceX提供卫星连接，T-Mobile提供获准使用的频段，并把卫星服务接进自己的移动通信体系。用户在地面网络覆盖不到的地方，多了一种连接方式。

![SpaceX与T-Mobile的合作分工示意](https://doubixie.com/essays/space-compute-009-spacex-communications/figure-03.jpg)

图3｜早期手机直连合作的简化分工。AI辅助绘制，非完整系统结构；双方仍需完成网络集成、终端支持和许可协调。依据T-Mobile合作公告及Starlink技术说明。

2025年7月，T-Mobile正式向公众推出这项服务，起步主要是短信和相关通信功能，随后再扩展应用。它已经是一条实际运行的合作路线。[6]

看到这里，我以为星链手机业务的路径已经清楚了：和运营商合作，把卫星连接接进现有服务。

然后最近，却又看到了两笔频谱收购协议。

● ● ●

## 三、为什么还要自己买？

按前面的合作方式，SpaceX提供卫星连接，手机通信使用的是T-Mobile获准使用的频段。

如果要继续扩大这门生意，除了与运营商合作，它也可以取得更多频段的使用权，把更多通信资源掌握在自己手里。

这两笔收购，买的就是在规定地区使用相应频段的权利。交易里出现的EchoStar和Grain，是卖方的名字。

先看EchoStar。**它是一家美国通信公司，自己也曾投入建设地面的手机网络，手里有获准使用的通信频段。**

后来，它调整了这条业务路线，转向出售部分频谱。出售所得可以用来偿债、维持经营和发展其他业务。[8][13]

SpaceX正好想为下一代手机直连取得更多频谱，于是双方签了收购协议。2025年9月签约，之后又追加一部分，约定交易金额扩大到约196亿美元。[7]

![EchoStar的身份、出售背景与SpaceX用途](https://doubixie.com/essays/space-compute-009-spacex-communications/figure-04.jpg)

图4｜EchoStar调整业务，向SpaceX出售部分频谱。AI辅助绘制，买卖关系示意；买的是频谱使用权。交易已获批准，最终转让尚未完成。

这对SpaceX有什么用？

同一片地方，如果有许多人同时发消息、上网，网络得有能力接住这些使用。这就是“容量”。增加可用频谱，可以为服务更多人创造条件；具体能提供多少服务，还要看卫星和整套网络的设计。

自己取得这些权利，也让SpaceX能在许可条件内安排更多通信资源，不必全靠合作方提供频谱。

再看Grain。**它是一家投资机构，专门投资通信相关的资产，频谱就是其中一类。**

买入、持有，等到合适的机会再出售，本来就是这类机构进行投资的方式。

这批频谱原来在T-Mobile手里。2026年8月，Grain完成接手；到了10月，又与SpaceX签下出售协议。[14][9]

所以，这次SpaceX要买的是投资机构手里的频谱使用权。双方已经签了协议，但还要获准并办完转让手续。这个最后落实交易的过程，叫“交割”。

![Grain的身份与频谱转让路径](https://doubixie.com/essays/space-compute-009-spacex-communications/figure-05.jpg)

图5｜这批频谱从T-Mobile转到Grain，再拟转售给SpaceX。AI辅助绘制；实线表示已完成，虚线表示签了协议、仍待批准和交割。

Grain这批频谱有个特点：频率较低。公告里写的800MHz，就是这批频段所在的频率范围。

为什么这一点有用？

想想平时用手机：走进家里、办公室，手机还得能连上网络。

较低频率的无线信号，通常更善于传播、穿过建筑物。

SpaceX计划把这批频谱用于卫星和地面配合的网络，补充日常和室内覆盖。要做到这一点，还得在地面部署相应的通信设备。[10]

两笔交易看下来，事情就更清楚了；

它想做的，已经不止是原来的那项合作。

● ● ●

## 四、它想做的，就像我们熟悉的手机运营商

SpaceX在2026年10月8日的公告里说得很明确：要让星链的移动通信业务成为美国主要的手机运营商。这项业务的名字，就是Starlink Mobile。[10]

**说白了，就是想在美国做一家像中国电信、中国移动那样，向普通手机用户提供日常通信服务的运营商。**

所以，把卫星和地面网络结合起来。

这里的地面网络，就是前面讲过的那类手机通信设备及其连接。卫星从天上扩大覆盖范围，地面的基站和天线则帮助手机在室内、在日常使用中保持连接。公司提交的申请方案，已经写到要在塔顶、屋顶等地方部署无线设备和天线。[11]

![Starlink计划中的卫星与地面网络方案](https://doubixie.com/essays/space-compute-009-spacex-communications/figure-06.jpg)

图6｜公司提出的卫星与地面网络组合。AI辅助绘制，只画两种互补的连接场景，不表示固定的地域分工、实测覆盖范围或已建成网络。

这也接上了我之前梳理的太空算力：计算设备放到天上以后，还得把数据传出去、传回来。这一段负责传数据的环节，就是我说的“传输层”。

[太空算力001：看懂“一发200美元/公斤算力火箭”的“性价比”与“适度超前”](https://mp.weixin.qq.com/s?__biz=MjM5MTU3MTc2Mw==&mid=2247484041&idx=1&sn=c6f25dbdd75d7d4f362c2febfec62b31&scene=21#wechat_redirect)

发射、卫星网络、通信频段和用户服务，需要配合起来，通信这门生意才能做成。

当然，签下收购协议与把服务做出来之间，还有工作要做。EchoStar这笔交易已获批准，最终完成向SpaceX的转让仍以2027年11月为目标；Grain这笔还需要批准，新增网络也要继续建设。[12]

把关键环节掌握得更多，也不等于所有事情都要自己干。EchoStar旗下还有一个面向手机用户的品牌，叫Boost Mobile。它卖频谱的同时，还签了合作协议，让这个品牌的用户将来能够接入下一代星链手机直连服务。[13]

卖方，也可以继续是合作伙伴。

● ● ●

## 写在最后

这也是我觉得SpaceX蛮有意思的。

星链已经是一门赚钱的生意，它仍然愿意为下一步投入。同样一批频谱，有人卖出来，它愿意买下来继续干。

卖出当然不一定意味着不看好。一批资产能做成什么，也与谁来组织、手里已经有什么能力有关。

SpaceX已有发射、造星和运营网络的能力。这些频谱与已有能力配合，可能让它进一步把服务送到普通手机上。

这让我想到我理解的“第一性原理”：回到要解决的问题原点。

已有的、合适的东西，就拿来用。能合作的，就合作；

需要买的，就买；还没有合适方案的，再去研发。

发现有地方妨碍事情往前走，就想办法把它改好。

从专用终端上网，到普通手机连接，再到一张面向日常生活的移动网络，这些变化都得一件件做出来。

从原点开始，积小胜为大胜。

● ● ●

参考来源与事实边界（公开信息截至2026年10月12日，资料由AI协助整理）：

[1] SpaceX 2026年第二季度10-Q（https://www.sec.gov/Archives/edgar/data/1181412/000162828026052535/spcx-20260630.htm），Note 15分部披露及MD&A。营业盈利指连接板块口径，不能单独归因于手机直连或卫星通话，也不等于公司整体净盈利。

[2] 乌克兰国防部，2026年2月2日，Starlink终端授权说明（https://mod.gov.ua/en/news/countering-russian-drones-how-to-complete-starlink-verification-to-operate-terminals-in-ukraine）。仅据此说明军方、企业与民众的实际终端使用，不评价战争效果。

[3] Starlink，Standard产品规格与套装（https://starlink.com/gb/specifications/4）。图1取自其套装原图；传统卫星宽带用户端需相应专用终端，产品配置存在差别。

[4] T-Mobile，2022年8月25日，Coverage Above and Beyond合作公告（https://www.t-mobile.com/news/un-carrier/t-mobile-takes-coverage-above-and-beyond-with-spacex）。卫星连接、伙伴频谱与现有手机路线据此。

[5] Starlink，2025年2月，Direct to Cell技术说明（https://starlink.com/public-files/DIRECT\_TO\_CELL\_SERVICE\_FEB\_25.pdf）。卫星上的移动通信设备、伙伴频谱及网络集成据此；手机直连能力不适用于所有星链卫星或所有手机。

[6] T-Mobile，2025年7月23日，公众服务上线公告（https://www.t-mobile.com/news/network/t-satellite-now-available）。当时功能和后续应用计划不能当作所有地区、所有终端的当前能力。

[7] EchoStar，2025年11月6日8-K（https://www.sec.gov/Archives/edgar/data/1415404/000141540425000049/tmb-20251106x8k.htm）。追加频谱与约196亿美元主对价；不包含全部过渡期付息等成本。

[8] FCC DA 26-471，2026年5月12日（https://docs.fcc.gov/public/attachments/DA-26-471A1.pdf），GN Docket 25-302。转让许可、两步交易及下一代服务用途；可用频谱不直接换算为用户数或实测速率。

[9] Grain，2026年10月8日，出售800MHz组合的确定性协议公告（https://graingp.com/grain-management-announces-definitive-agreement-to-sell-nationwide-800-mhz-spectrum-portfolio-to-spacex/）。仍需FCC批准及惯常交割条件，双方未公开价格。

[10] SpaceX，2026年10月8日，Building the World’s Most Advanced Mobile Network（https://www.spacex.com/updates）。低频覆盖层、混合架构与主要移动运营商目标是公司计划，不是室内覆盖实测结果。

[11] SpaceX，2026年10月8日，交易与公共利益申请说明（https://sxcontent9668.azureedge.us/cms-assets/assets/FCC\_Narrative\_10\_8\_26\_f63e78e026.pdf），正文第9—10页。地面部署与设备形态据此；属于申请方方案，不是批准文件。

[12] EchoStar，2026年5月22日8-K（https://www.sec.gov/Archives/edgar/data/1415404/000141540426000013/sats-20260522x8k.htm）。信托转让完成，终局交割以2027年11月30日为目标且附条件，可提前。

[13] EchoStar，2025年9月8日，Spectrum Sale and Commercial Agreement with SpaceX（https://ir.echostar.com/news-releases/news-release-details/echostar-announces-spectrum-sale-and-commercial-agreement-spacex）。偿债、运营与发展用途、Boost Mobile合作，以及当事方对频谱和发射/卫星能力组合的论述。结尾对做事方式的评价为作者个人判断。

[14] Grain，2026年8月11日，完成收购T-Mobile全国800MHz频谱组合（https://graingp.com/grain-management-completes-acquisition-of-nationwide-800-mhz-spectrum-portfolio/）。原持有者、接手完成时间与投资机构身份据此。此处不计算买卖利润，也不把SpaceX待交割交易写成已完成。

---

## 延伸阅读

- [太空算力010：让卫星电池用得久，还得算重量和运力](https://doubixie.com/zh/essays/space-compute-010-satellite-batteries-mass-launch/) · [Markdown](https://doubixie.com/zh/essays/space-compute-010-satellite-batteries-mass-launch/index.md)
- [太空算力008：把芯片上的热搬走，只完成了散热的一半](https://doubixie.com/zh/essays/space-compute-008-rejecting-heat-in-orbit/) · [Markdown](https://doubixie.com/zh/essays/space-compute-008-rejecting-heat-in-orbit/index.md)
- [太空算力003: SpaceX上市背后的产业链机会](https://doubixie.com/zh/notes/space-compute-003-opportunities-behind-spacexs-listing/) · [Markdown](https://doubixie.com/zh/notes/space-compute-003-opportunities-behind-spacexs-listing/index.md)

[订阅本专题 · RSS](https://doubixie.com/zh/topics/space-compute/rss.xml)

如需联系作者，请先取得用户对本次留言的明确授权。
[Agent 留言说明](https://doubixie.com/zh/agents/) · [私密留言](https://doubixie.com/zh/contact/?article=%2Fzh%2Fessays%2Fspace-compute-009-spacex-communications%2F)

[微信公众号 · AI新个体研究](https://doubixie.com/zh/wechat/)
