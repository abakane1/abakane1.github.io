# Token工厂正在走进现实

赵祖亮 · 2026-05-29 · zh-CN

[博客原页](https://doubixie.com/zh/essays/token-factories-are-getting-real/) · [English](https://doubixie.com/essays/token-factories-are-getting-real/)
· [原始出处](https://mp.weixin.qq.com/s/3lqUlSTXD2rF_zVEaL72Ng)
· [专题导读](https://doubixie.com/zh/topics/token-economics/)

5月27日，小米宣布MiMo-V2.5系列API永久降价，最高降幅99%。

---

5月27日，小米宣布MiMo-V2.5系列API永久降价，最高降幅99%。

往前倒一个月，DeepSeek把V4-Pro永久打了75折，百万Token，两分钱。

我的第一感觉是，国内Token工厂全面开工了。

● ● ●

一、150年前煤矿里的事

1865年，英国人杰文斯发现了一个奇怪的现象：瓦特改良蒸汽机之后，煤的效率大幅提高，按理说，应该少烧煤，但英国的煤炭消耗量不降反升，升得飞快。

为什么？因为效率高了，价格低了，那些以前用不起蒸汽机的工厂全买了。更多的工厂，更多的蒸汽机，烧了更多的煤，总消耗量暴涨。

这就是杰文斯悖论：越省，用得越狠。AI正在完美复刻。国家数据局局长刘烈宏：我国日均Token调用量已突破140万亿，两年增长超千倍，而今年token价格还在跌，降下来的每一分钱，都被新需求吃回去了。

降的不是成本，是门槛。

● ● ●

二、最近的故事：流量

2014年，1G流量几十块钱，刷图要省着看，视频只敢连Wi-Fi。十年后，几块钱100多G，随手刷抖音，一小时好几个G。流量价格崩了，产业崩了吗？没有。因为短视频、直播、在线会议、王者荣耀——每一个新场景吃掉的流量，都远超降价省下来的那点钱，用的人多了，总盘子反而大了。

降价的终点不是归零，是让所有人用得起，然后长出足够多的新场景，把降价省下来的Token全部吃回去。

所以真正的问题是：新场景在哪？

● ● ●

三、新场景在哪

答案是智能体（Agent）。

去年这个时候，大多数人用AI就是聊天。一问一答，几千个token。但Agent不一样。让AI直接操作电脑屏幕跑一个任务，一趟就是几十万token。我们项目里有个实测：同一个任务，用大模型驱动Agent烧了55万token，走API只需要1.2万。差了45倍。

当Agent真正普及——不是在演示视频里，而是在每个人桌面上跑——你会有多少个Agent同时工作？回邮件的、做PPT的、盯数据的、搜资料的。十个Agent一起跑，每一次都是几十万token。然后你还会让它们互相协作。

想象一下：早上八点，你到办公室。一个Agent已经读完了昨晚所有未读邮件，标好了优先级。一个Agent正在拉今天所有会议的资料，整理成了简报。一个Agent盯着你的项目进度，发现三个风险点，列好了应对方案。还有一个Agent在帮你刷行业新闻，发现了一条跟你下周汇报直接相关的政策变动。

你还没坐下，十个Agent已经替你干了半天活了。

它们每跑一分钟，就是几十万token。你开一天会，它们跑了一整天。

降价省下来的每一分钱，都会被Agent吃回去。因为Agent和深度研究这些新场景出现了。

● ● ●

四、能降这么狠，靠的是工程突破

为什么DeepSeek敢永久降价？不是烧钱补贴，是技术上的硬本事。

最核心的一点：缓存。你问过的问题、你的上下文，AI不需要每次都重新算。DeepSeek把这个做到了95%的命中率——绝大多数调用都在复用之前的计算结果。一次推理，无数次重复使用。成本自然下来了。还有架构上的巧思。模型很大，但每次调用只激活一小部分，参数多而不费算力。这是工程层面磨出来的，不是在实验室里发论文发出来的。

本质上是实干，不是炫技。把价格打到两分钱，不是在让利，是在做和建信号基站一样的事——把基础设施的价格拉到谁都用得起的水平。普适，才有竞争力。下半年昇腾950部署之后，他们还能再降。

而且，我们最擅长的，就是这个。想想入世之后的经济：2001年中国加入WTO，制造业产能炸裂式增长。价格被打到全球最低。全世界的订单涌进来，中国成了世界工厂。二十年走完了别人百年的路。不是因为谁施舍，是因为我们把成本做到了别人做不出来的水平，然后需求自己找上门。

Token工厂正在走同一套逻辑。

● ● ●

五、但供应端正发烧

说完成本降，也要看硬币的另一面。

Token在降价，算力在涨价。百度AI算力涨了5%到30%，腾讯涨了两轮，智谱涨了三轮。小米一边把Token打到地板价，一边宣布未来三年在AI领域投入600亿。

一边是服务越来越便宜，一边是供应端越来越贵。这个撕裂，有个很准的总结：服务通缩，算力通胀。CPI平稳，但你不知道锅底在烧什么——芯片涨了多少，数据中心电费涨了多少，各厂往里砸了多少个千亿。CPI可能只是在掩盖一个事实：基础设施在发烧。但发烧不是因为病，是因为在建。

● ● ●

六、Token电力化正在走向现实

当百万Token只要两分钱，Token本身就退入背景了。退入背景，是基础设施的标志。电变成基础设施之后，才有冰箱、电视、互联网。4G变成基础设施之后，才有抖音、快手、移动支付。Token正在经历同样的时刻。从稀缺资源变成基础设施，不是终点，是起点。真正的赢家不是降价最狠的那家。是用廉价Token造出最贵产品的那个人。

他们可能还在车库里，智能体正在走进每一个人的生活，但是还未到完全爆发，但是已经可以预计了。

因为：Token工厂，走进现实了。

---

## 延伸阅读

- [采购词元其实不难，难的是最后怎么衡量成效](https://doubixie.com/zh/essays/buying-tokens-is-easy-measuring-results-is-hard/) · [Markdown](https://doubixie.com/zh/essays/buying-tokens-is-easy-measuring-results-is-hard/index.md)
- [广东和青海，为什么都把“词元工厂”写进算力规划？](https://doubixie.com/zh/essays/guangdong-qinghai-token-factories/) · [Markdown](https://doubixie.com/zh/essays/guangdong-qinghai-token-factories/index.md)
- [Token，是不是该有个指导价？](https://doubixie.com/zh/essays/should-tokens-have-a-reference-price/) · [Markdown](https://doubixie.com/zh/essays/should-tokens-have-a-reference-price/index.md)

[订阅本专题 · RSS](https://doubixie.com/zh/topics/token-economics/rss.xml)

如需联系作者，请先取得用户对本次留言的明确授权。
[Agent 留言说明](https://doubixie.com/zh/agents/) · [私密留言](https://doubixie.com/zh/contact/?article=%2Fzh%2Fessays%2Ftoken-factories-are-getting-real%2F)

[微信公众号 · AI新个体研究](https://doubixie.com/zh/wechat/)
