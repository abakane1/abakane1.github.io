# 从卖流量到卖 Token：运营商的Token值得买吗？

> 此中文版本据英文版重构。

赵祖亮 · 2026-06-20 · zh-CN

[博客原页](https://doubixie.com/zh/essays/are-carrier-tokens-worth-buying/) · [English](https://doubixie.com/essays/are-carrier-tokens-worth-buying/)
· [原始出处](https://mp.weixin.qq.com/s?__biz=MjM5MTU3MTc2Mw==&mid=2247484512&idx=1&sn=026223686d2c2138a23f1fe8459bda7c)
· [专题导读](https://doubixie.com/zh/topics/token-economics/)

中国电信出了一个每月 9.90 元、含 1,000 万 Token 的套餐。

---

中国电信出了一个每月 9.90 元、含 1,000 万 Token 的套餐。第一反应是便宜。再算一步，1,000 万 Token 到底能做多少活？

## 把价格放到一件活旁边

写产品介绍这样不算太简单的请求，可能用 2,000 到 5,000 Token。按 3,000 算，1,000 万可以做约 3,333 次。如果用完，平均一单 0.003 元。

我当时参照的 GPT-4o 报价是每百万输入 5 美元、输出 15 美元。3,000 全按输出算是 0.045 美元，按当时示例汇率折约 0.32 元。现实是一部分输入一部分输出，差距会缩小。两个还不是同一个产品。运营商卖跨模型的额度，OpenAI 卖的是某个模型的能力。

## 公开能查到哪些套餐

| 运营商 | 套餐 | 价格 | 额度 | 每百万 Token（元） |
| --- | --- | --- | --- | --- |
| 中国电信 | 个人及家庭 | 9.90 元/月 | 1,000 万 | 0.99 |
| 中国电信 | 开发者入门 | 39.90 元/月 | 1,500 万 | 2.66 |
| 上海移动 | 通用办公 | 1 元 | 40 万 | 2.50 |
| 北京移动 | 一次性算力包 | 5.99 元 | 1,000 万 | 0.599 |
| 江苏移动 | 试用 | 5 元 | 250 万 | 2.00 |
| 湖北联通 | Token 套餐 | 未披露 | 600 万、1,200 万、1,800 万 | 未披露 |

北京移动最便宜的是一次性包，月包要 24.99 元。另一头是电信开发者包，每百万 2.66 元。《科创板日报》5 月 21 日探访上海营业厅时，电信有价目表，移动的线上业务柜台卖不了，联通当地还没上线。宣传到能买，中间有段距离。

光大证券估算，国内运营商的 Token 均价比海外云低八成以上。原文也拿约 2 元每百万的阿里云 Qwen Turbo 做了参照。运营商额度通常可以用多项服务，包括 DeepSeek、Kimi 和自有模型。要是这些模型能做我手上的活，便宜就有用。要用指定模型，或者某件事对准确率要求高，我还是会直接买对应的 API。

## 怎么看计价表

几句指令交给智能体，几万、几十万 Token 转眼就没了。输入输出分开定价，碰到缓存又另算。运营商统一额度，换算还可能不同。电信分析师马继华对澎湃新闻说，用户看不清钱怎么扣，计费要更简单、更便宜，服务才能做大。

交一份 5,000 Token 的报告，收回 500 Token 的摘要，输入和输出分开计费的服务会分别收费。套餐可能按同一套公式扣。先看看表在计什么，再比单价。

## 运营商能卖一点确定性

运营商把网络、算力和账单放在一起。当时看到的数字是电信八大枢纽之间低于 12 毫秒，移动算力 92.5 EFLOPS，电信 91 EFLOPS。按所引口径，三大运营商合计接近国内数据中心市场的一半。任务在自家机房和网络跑，时延和可用性有可能更稳。一个每次等三秒、偶尔超时的便宜代理，用下来不一定划算。

个人可以拿 9.90 元试一试。开发者、小企业拿自己的工作测稳定性和准确率。量大的客服、普通文档可能适合便宜的大包，代码和分析也许值得买专门的 API。大企业和政务采购还有部署、合规方面的账，挂牌价只是谈的起点。

运营商从卖语音、卖流量走到卖 Token。国家数据局局长刘烈宏在 3 月把 Token 说成智能时代的价值计量单位。按文中所引数据，电信和联通用于算力的投资占比都超过 35%，移动也在扩张。先拿小任务试，最后谁能走得远，要看能不能又便宜又好用，而且一直好用。

---

## 延伸阅读

- [采购词元其实不难，难的是最后怎么衡量成效](https://doubixie.com/zh/essays/buying-tokens-is-easy-measuring-results-is-hard/) · [Markdown](https://doubixie.com/zh/essays/buying-tokens-is-easy-measuring-results-is-hard/index.md)
- [广东和青海，为什么都把“词元工厂”写进算力规划？](https://doubixie.com/zh/essays/guangdong-qinghai-token-factories/) · [Markdown](https://doubixie.com/zh/essays/guangdong-qinghai-token-factories/index.md)
- [腾讯这次开源，为什么对词元工厂很有意义？](https://doubixie.com/zh/notes/tencent-open-source-token-factory-signal/) · [Markdown](https://doubixie.com/zh/notes/tencent-open-source-token-factory-signal/index.md)

[订阅本专题 · RSS](https://doubixie.com/zh/topics/token-economics/rss.xml)

如需联系作者，请先取得用户对本次留言的明确授权。
[Agent 留言说明](https://doubixie.com/zh/agents/) · [私密留言](https://doubixie.com/zh/contact/?article=%2Fzh%2Fessays%2Fare-carrier-tokens-worth-buying%2F)

[微信公众号 · AI新个体研究](https://doubixie.com/zh/wechat/)
