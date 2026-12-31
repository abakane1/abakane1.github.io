# 广东和青海，为什么都把“词元工厂”写进算力规划？

> 此中文版本据英文版重构。

赵祖亮 · 2026-11-29 · zh-CN

[博客原页](https://doubixie.com/zh/essays/guangdong-qinghai-token-factories/) · [English](https://doubixie.com/essays/guangdong-qinghai-token-factories/)
· [原始出处](https://mp.weixin.qq.com/s?__biz=MjM5MTU3MTc2Mw==&mid=2247486098&idx=1&sn=59994fb0f7f64903a2b4736b79375387)
· [专题导读](https://doubixie.com/zh/topics/token-economics/)

11 月 26 日，广东公开《广东省算力发展“十五五”规划》。文件成文于 11 月 6 日，经省政府同意，由省政务服务和数据管理局、省发展改革委联合印发。

---

11 月 26 日，广东公开《广东省算力发展“十五五”规划》。文件成文于 11 月 6 日，经省政府同意，由省政务服务和数据管理局、省发展改革委联合印发。[^1]

早在 6 月，《经济参考报》梳理了 31 个省级“十五五”规划纲要，发现个个都提到了算力。[^2] 广东又往前走了一步，专门给算力做了一个五年规划。我查了查还有谁这么做。青海 8 月 25 日也出了《青海省绿色算力产业发展“十五五”规划》。[^3] 一件事值得拿出来单编一个规划，可见两省都挺认真。

![配图 1：^2 广东又往前走了一步，专门给算力做了一个五年规划](https://doubixie.com/essays/guangdong-qinghai-token-factories/figure-01.png)

广东想把珠三角的制造、互联网、跨境业务接上算力服务。青海想就地用可再生能源，多做模型部署和运营。起点差得很远，两个规划却用了同一个挺具体的词：**词元工厂**。

| | 广东算力发展规划[^1] | 青海绿色算力产业规划[^3][^4] |
| --- | --- | --- |
| 谁发，何时发 | 省政务服务和数据管理局、省发展改革委。11 月 6 日成文，26 日公开。 | 省政府，8 月 25 日成文。 |
| 在哪提到词元工厂 | 第五部分现代服务业下，词元经济专栏 10。 | 第七部分，建设绿色词元工厂，做交易分销，探索词元出海。 |
| 从哪里起步 | 制造和跨境需求集中在珠三角。低时延节点也要考虑清洁电力供给。 | 据 3 月省产业活动披露，清洁能源装机占比超过 93%，着眼于把电留在本地做成产品。[^5] |
| 地理与任务安排 | 广州、深圳聚焦低时延业务。到 2030 年，韶关到省内主要城市的网络时延目标是不超过 5 毫秒。 | 西宁—海东推动数据中心由存储往计算转，海西州、海南州做灾备、渲染、训练等。 |
| 主要措施 | 支持在广深数据交易场所设词元交易专区，经汕头海缆提供跨境服务，在韶关设跨境算力专区。 | 绿电变绿算，绿算变绿词元。完善计量、定价、结算，探索海外服务。 |

## 词元工厂到底交付什么？

企业真拿模型来干活，希望结果可靠、反应快，每百万 Token 价格合适。看几组 2026 年的数据，买卖两边正在长什么样子。

| 指标 | 公开数字 | 口径 |
| --- | --- | --- |
| 3 月全国日均 Token 调用量 | 超过 140 万亿，2024 年初约 1,000 亿。 | 《人民日报》引国家数据局。[^6] |
| 6 月全国日均 Token 调用量 | 一份资料说 6 月底超 500 万亿，央视另一份报道说到 6 月超 175 万亿。 | 都是下限，公开信息不足以把两个数字按同一口径放在一起。[^7][^8] |
| 2030 年推理占国内智能算力需求之比 | 预计达到 85%。 | 赛迪研究院副院长刘文强在 2026 世界计算大会作出的预测。[^9] |
| 2025 年国内智能算力卡时利用率 | 约 36.8%，38 亿可用卡时用了约 14 亿。 | 新华社引中国信通院。指标是卡时利用，和数据中心机柜空置是两回事。[^10] |

![配图 2：企业真拿模型来干活，希望结果可靠、反应快，每百万 Token 价格合适](https://doubixie.com/essays/guangdong-qinghai-token-factories/figure-02.png)

![配图 3：企业真拿模型来干活，希望结果可靠、反应快，每百万 Token 价格合适](https://doubixie.com/essays/guangdong-qinghai-token-factories/figure-03.png)

此前我写过[腾讯开源与词元工厂](https://doubixie.com/zh/notes/tencent-open-source-token-factory-signal/)。简单说，**词元工厂是在运行的数据中心上，再加模型部署、推理优化和按量计费**。机柜、供电、PUE 还要算。交付时又多了一个账，模型、精度、输入输出长度、时延要求都放到同一个标准下，看每瓦每秒能吐出多少词元，或者一度电能跑多少词元。原来卖算力时间，现在试着卖可以计量的模型服务。

## 青海，有电想就地用起来

青海的规划提了三个台阶，绿电变绿算，绿算变绿词元。[^4] 西宁—海东现有数据中心，计划由存储往计算转。海西州、海南州有清洁能源和荒漠土地，可以接灾备、渲染、训练等业务。[^3]

![配图 4：青海的规划提了三个台阶，绿电变绿算，绿算变绿词元](https://doubixie.com/essays/guangdong-qinghai-token-factories/figure-04.jpg)

据报道，中国移动青海高原大数据中心二期投运了绿色词元中心，本地“青稞 Token”算力卡产品可以调用模型 API。[^11] 今年公开的两件事，给西部绿算提供了两个不同的用法。

春节期间通义千问“第一杯奶茶”活动，9 小时超过 1,000 万单，请求峰值每秒 80 万。这是整个活动的规模。青海参与支撑活动的一个算力集群，用的是 100% 可再生电。[^12]

![配图 5：这是整个活动的规模](https://doubixie.com/essays/guangdong-qinghai-token-factories/figure-05.jpg)

7 月 14 日做了一次调度试验。无锡把一些非实时任务移到青海大学超算中心，青海又把一些本地作业挪到中午。两项调整合起来，调动约 2 PFLOPS 算力，多消纳约 984 千瓦时可再生电。[^13]

## 广东，先做市场和跨境通道

![配图 6：7 月 14 日做了一次调度试验](https://doubixie.com/essays/guangdong-qinghai-token-factories/figure-06.jpg)

7 月 30 日，广东省词元交易与服务中心在广州南沙揭牌。省政务服务和数据管理局统筹，依托广州数据交易所建设。[^14] 11 月 11 日，万数元启在广州越秀上线，12 家供应商签约入驻，广东联合电子服务签约采购。[^15]

汕头测试了一条通道，境外请求进入隔离区，推理结果再通过海缆出去。[^16] 到 9 月，公开报道提到汕头已有企业获相关业务审批，韶关跨境算力专区启用，韶关联通也和港澳企业签了服务协议。[^17]

![配图 7：汕头测试了一条通道，境外请求进入隔离区，推理结果再通过海缆出去](https://doubixie.com/essays/guangdong-qinghai-token-factories/figure-07.jpg)

## 有了网，大家能做什么？

![配图 8：汕头测试了一条通道，境外请求进入隔离区，推理结果再通过海缆出去](https://doubixie.com/essays/guangdong-qinghai-token-factories/figure-08.jpg)

要是有一批客户反复下单，词元工厂就有理由连成网。客户在一处下单，平台找到合适的地方，把活做了再一起对账。聚得起长期行业需求的企业，有可能牵出一条产业链。能跨区调度、计量、结算的平台，也许会成为一个节点。广东和青海各从自己的起点迈了一步，机会挺难得。

我最想看的是，真连成网以后，普通人能做出什么。按量买更方便、更可靠，小团队和个人就能多花点心思做面前的事。落到工厂和自己手里的东西，可能是一台家用机器人，一条线上好用的机械臂，也可能是每天揣着的手机添了一样新用法。

想看看，谁先做成一个。

*项目进度、政策数据和市场数字使用截至 2026 年 11 月 26 日的公开资料。*

[^1]: [广东规划通知](https://zfsg.gd.gov.cn/zwgk/gggs/content/post_4976840.html)、[广东规划全文转载](https://www.smartcity.team/policies/xinjijian/%E5%B9%BF%E4%B8%9C%E7%AE%97%E5%8A%9B%E5%8D%81%E4%BA%94%E4%BA%94%E8%A7%84%E5%88%92/)。
[^2]: [31 省纲要梳理](https://www.xinhuanet.com/tech/20260605/9df13fc3533b49299e6744c01f2ee006/c.html)。
[^3]: [青海规划通知](https://www.qinghai.gov.cn/xxgk/xxgk/fd/zfwj/202608/t20260831_429553.html)、[青海规划全文](https://www.escn.com.cn/news/show-2268619.html)。
[^4]: [青海政策解读](https://qhh.qinghai.gov.cn/html/1072/2026-09-01/content-4443.html)、[青海规划转载](https://www.keceyun.com/policy/newsdetail/779355.html)。
[^5]: [青海绿色算力产业活动](https://www.xinhuanet.com/20260328/9ec4640041dd4f2c869783eba7c8571a/c.html)。
[^6]: [3 月词元调用量](https://www.nda.gov.cn/sjj/swdt/mtsy/0325/20260325113219152129329_mobile.html)。
[^7]: [世界计算大会](https://gxt.hunan.gov.cn/gxt/ztzl/2026sjjsdh/qyfwnhqzcd/202611/t20261123_34108162.html)。
[^8]: [央视引估算](https://kepu.cctv.cn/2026/11/03/ARTI8hfZ6Vw7KCZx5EkzxMs0261102.shtml)。
[^9]: [刘文强谈推理](https://www2.xinhuanet.com/tech/20261120/8bf8f8fdba4c45b2b63720f6a71b9119/c.html)。
[^10]: [信通院卡时数据](https://www1.xinhuanet.com/info/20260921/2a77e6525a7f41c396bd766c4d50ed6a/c.html)。
[^11]: [移动青稞 Token](https://finance.sina.com.cn/jjxw/2026-09-30/doc-initqzmf2513943.shtml)。
[^12]: [千问春节活动](https://www.qhnews.com/newscenter/system/2026/03/27/030534670.shtml)。
[^13]: [无锡至青海调度](https://paper.people.com.cn/zgnyb/pc/content/202607/27/content_30171890.html)。
[^14]: [广东词元中心启用](https://zsj.gz.gov.cn/tpxw/content/post_10945774.html)。
[^15]: [万数元启上线](https://ep.ycwb.com/epaper/ycwb/html/2026-11/12/content_2975_772011.htm)。
[^16]: [汕头隔离区与海缆](https://www.shantou.gov.cn/stszcwyh/zwgk/content/post_2532718.html)。
[^17]: [汕头审批与韶关专区](https://www.cnbayarea.org.cn/news/focus/content/post_1338663.html)。

---

## 延伸阅读

- [采购词元其实不难，难的是最后怎么衡量成效](https://doubixie.com/zh/essays/buying-tokens-is-easy-measuring-results-is-hard/) · [Markdown](https://doubixie.com/zh/essays/buying-tokens-is-easy-measuring-results-is-hard/index.md)
- [开源要赢，为什么 Token 一定要有个基准价？](https://doubixie.com/zh/essays/why-open-source-ai-needs-a-benchmark-token-price/) · [Markdown](https://doubixie.com/zh/essays/why-open-source-ai-needs-a-benchmark-token-price/index.md)
- [腾讯这次开源，为什么对词元工厂很有意义？](https://doubixie.com/zh/notes/tencent-open-source-token-factory-signal/) · [Markdown](https://doubixie.com/zh/notes/tencent-open-source-token-factory-signal/index.md)

[订阅本专题 · RSS](https://doubixie.com/zh/topics/token-economics/rss.xml)

如需联系作者，请先取得用户对本次留言的明确授权。
[Agent 留言说明](https://doubixie.com/zh/agents/) · [私密留言](https://doubixie.com/zh/contact/?article=%2Fzh%2Fessays%2Fguangdong-qinghai-token-factories%2F)

[微信公众号 · AI新个体研究](https://doubixie.com/zh/wechat/)
