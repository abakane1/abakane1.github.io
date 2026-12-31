# 太空算力020：卫星为什么要在天上解码一段视频？

赵祖亮 · 2026-12-09 · zh-CN

[博客原页](https://doubixie.com/zh/essays/space-compute-020-decoding-video-in-orbit/) · [English](https://doubixie.com/essays/space-compute-020-decoding-video-in-orbit/)
· [原始出处](https://mp.weixin.qq.com/s/WR181P66RA3LCmj2vEBjcD3UFFG1ny5zBCQ93fsAxd7wNCgT3OvBZ0FVQ7LeFPR8ss8pACfH86l)
· [专题导读](https://doubixie.com/zh/topics/space-compute/)

国星宇航和中国电信人工智能研究院披露了一次在轨试验：先把弱网现场视频压缩为词元流上传，再让卫星在轨解码回视频下发给地面接收点。

---

你好，我是赵祖亮。

想象一下，深山里刚下过一场暴雨。巡山的人走到半路，发现前面一截山路塌了。他掏出手机拍了一段，想发给山外的同事，让他们看看塌成了什么样。

他在手机上点了发送。进度条半天不动，山里的手机信号太差了。队里带了卫星通信设备，找了块开阔地，连上了卫星。可往天上发东西很慢，几行字还能发，刚拍的那段视频太大，还是传不动。

光发一句「路塌了」，山外的人也不知道路还能不能走。能不能少传一点东西，最后还能让他们看到画面？

![2026 年 9 月，江西遂川抢险通信现场](https://doubixie.com/essays/space-compute-020-decoding-video-in-orbit/figure-01.jpg)

*图1｜2026 年 9 月，江西遂川抢险通信现场。中国电信江西分公司供稿，央广网刊发。*

12 月 2 日，国星宇航和中国电信人工智能研究院披露了一次在轨试验，试的就是怎么把弱网现场的视频传出去。他们先把视频压小了发上去，再让卫星把画面解出来、传回地面。除了山区，国星宇航还提到了海上、应急救灾和偏远作业现场。这些都是他们看好的应用场景。[1, 2]

● ● ●

回到山里。巡山的人把刚拍的视频交给手边的设备。设备用 AI 把视频压成一串数字。拿这种压缩办法来说，可以留下一些关键画面，再用更少的数据记下画面前后怎么变，给后面重建视频用。这串压小了的数字，就叫「词元流」。[3]

为什么要传这串数字？因为山里往天上发东西慢，同一条链路上，数据少一点，就能早一点发完。国星宇航说，这次试验里，1080P 视频的压缩比约为 40 倍。现场设备先算一遍，往天上只发压小了的那串数字。[1]

![视频经过编码变成压缩词元，再由模型重建画面](https://doubixie.com/essays/space-compute-020-decoding-video-in-orbit/figure-02.png)

*图2｜视频经过编码变成压缩词元，再由模型重建画面。截取自中国电信人工智能研究院团队论文图 1 下半部分。*

● ● ●

卫星可以把这串数字转发给地面站。指挥中心收到以后，当场就能把画面解出来。人在站里看，这段视频就已经送到了。

![NASA 白沙地面站天线](https://doubixie.com/essays/space-compute-020-decoding-video-in-orbit/figure-03.jpg)

*图3｜NASA 白沙地面站天线，用于说明固定地面接收设施。摄影来源 NASA。*

那这次为什么在卫星上解？公告里有一句话，说他们想把视频发给更多没有这套解码能力的地面接收点。

比如，另外几处救援点也要看。那些地方接得到卫星信号，设备能放视频，却解不了那串数字。指挥中心看到了，其他几处还是看不到。[1, 2]

能播放视频，和能把词元流变回视频，是两回事。

后者要装上配套的 AI 模型，还得有设备能及时跑完它。中国电信团队用同一块显卡处理同一小段高清视频，解码比编码花的时间长得多。临时指挥点未必备有这一套。[3]

试验里的做法，是让卫星用自己的芯片跑解码模型，先把这串数字变回视频，再用相对宽裕的下行把视频发出去。各处只要有设备能接收和播放视频，就能看着现场做判断。[1]

![国星宇航披露的星上解码链路](https://doubixie.com/essays/space-compute-020-decoding-video-in-orbit/figure-04.png)

*图4｜国星宇航披露的星上解码链路。港交所中文版公告第 1 页。*

![两条路的解码位置与下行内容对照](https://doubixie.com/essays/space-compute-020-decoding-video-in-orbit/figure-05.png)

*图5｜两条路的解码位置与下行内容。左栏为地面方案示意，右栏根据国星宇航公告绘制。*

开头那张照片拍的是江西遂川抢险。抢修人员背着卫星站进村，给前方记者接上网，把现场视频发出去。江苏的远洋执法船也做过测试。船上把机舱和甲板的画面压小，再经卫星链路送到指挥中心。[4, 5]

突发情况很难预先知道哪里会断网，也很难知道谁会临时需要看现场。有设备的地面站可以解码。要是指挥点临时设在别处，手边只有能接收和播放视频的设备，卫星先把画面解好，就多了一种让那里也看到现场的办法。

到了最坏的时候，山路断了，地面的通信也断了，天上也许还剩一条路。

遥感卫星沿着轨道经过不同地方，可以从空中看哪里被淹了、哪条路断了。

通信卫星能把地面的人拍到的画面传出来。如果卫星上还有算力，能先把这段视频解出来，哪怕只有一处临时指挥点及时看到了现场，也可能让救援来得及。[6]

太空算力用在这里，我觉得有点返璞归真。

天上那条还能通的路，可能就是救命的路。

## 资料来源

1. 国星宇航，智传网在轨调用太空算力自愿公告，2026 年 12 月 2 日。https://www1.hkexnews.hk/listedco/listconews/sehk/2026/1202/2026120202176_c.pdf
2. 国星宇航，《國星宇航與中國電信完成智傳網太空算力調用驗證 探索AI通信的下一步》，亚太商讯，2026 年 12 月 3 日。https://tw.tradingview.com/news/reuters.com,2026-12-03:newsml_ACN112035:0/
3. 中国电信人工智能研究院团队，Generative Video Compression: Towards 0.01% Compression Rate for Video Transmission，v2，第 2.1 节及表 3。https://arxiv.org/html/2512.24300v2
4. 央广网，《中国电信紧急抢通遂川灾区通信“生命线”》，2026 年 9 月 6 日。https://jx.cnr.cn/dslb/20260906/t20260906_527806179.shtml
5. 新浪科技，《智传网（AI Flow）赋能视联网，破解空天地海弱网场景高清视频传输难题》，2026 年 5 月 8 日。https://finance.sina.com.cn/tech/roll/2026-05-08/doc-inhxefhp4231873.shtml
6. 国家航天局，《高分卫星助力陇南泥石流灾害应急救援》。https://www.cnsa.gov.cn/n6758823/n6758838/c6810077/content.html

---

## 延伸阅读

- [太空算力019：卫星上天，也要做环评？](https://doubixie.com/zh/essays/space-compute-019-satellite-environmental-impact/) · [Markdown](https://doubixie.com/zh/essays/space-compute-019-satellite-environmental-impact/index.md)
- [太空算力018：硬件商和数据商之外，太空算力开始出现撮合平台了](https://doubixie.com/zh/essays/space-compute-018-orbital-compute-marketplaces/) · [Markdown](https://doubixie.com/zh/essays/space-compute-018-orbital-compute-marketplaces/index.md)
- [太空算力003: SpaceX上市背后的产业链机会](https://doubixie.com/zh/notes/space-compute-003-opportunities-behind-spacexs-listing/) · [Markdown](https://doubixie.com/zh/notes/space-compute-003-opportunities-behind-spacexs-listing/index.md)

[订阅本专题 · RSS](https://doubixie.com/zh/topics/space-compute/rss.xml)

如需联系作者，请先取得用户对本次留言的明确授权。
[Agent 留言说明](https://doubixie.com/zh/agents/) · [私密留言](https://doubixie.com/zh/contact/?article=%2Fzh%2Fessays%2Fspace-compute-020-decoding-video-in-orbit%2F)

[微信公众号 · AI新个体研究](https://doubixie.com/zh/wechat/)
