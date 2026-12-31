# Token工厂来了，你的"人效"是否该换个算法？

> 此中文版本据英文版重构。

赵祖亮 · 2026-05-15 · zh-CN

[博客原页](https://doubixie.com/zh/essays/token-factories-and-human-productivity/) · [English](https://doubixie.com/essays/token-factories-and-human-productivity/)
· [原始出处](https://mp.weixin.qq.com/s?__biz=MjM5MTU3MTc2Mw==&mid=2247483993&idx=1&sn=8e33563516ccb1d4942452dd56719e9d)
· [专题导读](https://doubixie.com/zh/topics/token-economics/)

词元工厂把 AI 基础设施的产出放到 API 上卖。我不用自己租 GPU、管服务器，也能拿模型干活。

---

词元工厂把 AI 基础设施的产出放到 API 上卖。我不用自己租 GPU、管服务器，也能拿模型干活。像给桌边接一条电线，接下来要看用多少，又换回来什么。

## 人效再添一项

旧算法拿产出除以人数和时间。十个人干八小时，把交付的东西除以这些工时，有它的用处。现在第一遍活常由模型做，这一份投入没算进去。

过去写份竞品分析，两个人做两周。智能体组成的小队，两小时能把初稿交给一个人。这个东西有多好还得验。只看省了几个人的时间，既看不出模型替大家做了多少，也看不出最后那一遍判断多值钱。

我想在原来的数旁边再放一个，**有用的产出，对应多少人、多少 Token**。模型花多少钱，最后支持的决定怎么样。一队用 100 万 Token 得到的答案，可能比另一队用 1,000 万所得的还好。500 万 Token 跑了一夜，早上没人用得上，就只是开销。

## 定个目标，再定预算

我给智能体小队先定要到的地方。研究员、作者这种称呼可以用，真正干活还是得先想做到什么、做到这儿要花多大力气。

投放广告的人算每次点击成本，还得算有没有回报。假设 80 万 Token 花约 30 元，做出的分析帮忙拿下一份 10 万元合同，两者量级差了三千多倍。分析只是签合同的一环，不能把 10 万元全算在模型头上。相同的钱做出一份花哨却没人用的报告，回报可以接近零。

团队可以定总预算、每件活的上限，也可以约定产出到什么水平值得再跑一次。

## Token 该花在哪

智能体容易在最先遇到的地方花太多。我可能给竞品调研 50 万，分析 10 万，写清楚报告 5 万，共 65 万。要是它在细枝末节上抠了 80 万，只剩 5 万做分析，活做得很勤，点还可能没抓住。把各段要用的力气分好，也是管 AI 项目的一部分。

人自己还要会用结果。五分钟能不能从长文里找出三条关键结论？能不能把任务交代清楚，用 5 万 Token 拿到含混的需求要花 50 万才拿到的东西？用量大、文档长，和以前漂亮的幻灯片一样，也可能藏着没做出的判断。

## 一笔竞品分析的帐

旧流程里，找材料三天，整数据两天，写报告改报告又一周。三到五个人转两周，产品经理至少搭进去 20 小时，直接人工至少几千元。需求听错了，或者证据少了一截，往往到最后才发现。

给智能体交代一件具体的事：看 A、B、C 三家定价和客户反馈，给证据和行动建议。约两小时出稿。产品经理半小时审，圈出一处太乐观、一组缺比较、一条和公司资源不合的建议，重跑几分钟。在这笔示例帐里，人不到一小时，Token 不到 100 元，直接复核和模型合起来不到 200 元，旧流程的人工至少 5,000 元。产品经理得真的能纠正它漏掉的地方，才能拿到这种好处。

我也碰到过反面。目标含糊，跑出 500 万 Token，几百元的账单配一份谁都用不上的报告。没人验，三个月前的数据还在里头，结论和公司不沾边。给它一个坏目标，智能体也能很快走到坏答案那里。

有词元工厂，起步便宜了。目标、回报和怎么分算力，仍要自己定。以后我想养个习惯，知道花了多少、拿到什么，下回从哪儿改。

## 原文所用数据

- 国家数据局公布，全国日均 Token 调用从 2024 年初约 1,000 亿，增至 2025 年底 100 万亿，2026 年 3 月超过 140 万亿。刘烈宏把 Token 视作智能经济的计量单位。
- 黄仁勋在 GTC 2026 把数据中心称为生产 Token 的工厂。
- 高盛 2026 年 5 月预计，2030 年全球 Token 消耗量为 2026 年的 24 倍。
- 中国信通院已启动全栈词元工厂服务评估。原文同时引用了部分云服务最高涨价 34%，以及 2026 年 2 月 H200 租金环比升 15%–30% 的报道。

---

## 延伸阅读

- [采购词元其实不难，难的是最后怎么衡量成效](https://doubixie.com/zh/essays/buying-tokens-is-easy-measuring-results-is-hard/) · [Markdown](https://doubixie.com/zh/essays/buying-tokens-is-easy-measuring-results-is-hard/index.md)
- [广东和青海，为什么都把“词元工厂”写进算力规划？](https://doubixie.com/zh/essays/guangdong-qinghai-token-factories/) · [Markdown](https://doubixie.com/zh/essays/guangdong-qinghai-token-factories/index.md)
- [腾讯这次开源，为什么对词元工厂很有意义？](https://doubixie.com/zh/notes/tencent-open-source-token-factory-signal/) · [Markdown](https://doubixie.com/zh/notes/tencent-open-source-token-factory-signal/index.md)

[订阅本专题 · RSS](https://doubixie.com/zh/topics/token-economics/rss.xml)

如需联系作者，请先取得用户对本次留言的明确授权。
[Agent 留言说明](https://doubixie.com/zh/agents/) · [私密留言](https://doubixie.com/zh/contact/?article=%2Fzh%2Fessays%2Ftoken-factories-and-human-productivity%2F)

[微信公众号 · AI新个体研究](https://doubixie.com/zh/wechat/)
