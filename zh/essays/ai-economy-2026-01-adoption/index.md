# 一份不含中国数据的2026年AI经济现状报告，我替大家读完了（上）

赵祖亮 · 2026-07-01 · zh-CN

[博客原页](https://doubixie.com/zh/essays/ai-economy-2026-01-adoption/) · [English](https://doubixie.com/essays/ai-economy-2026-01-adoption/)
· [原始出处](https://mp.weixin.qq.com/s?__biz=MjM5MTU3MTc2Mw==&mid=2247484689&idx=1&sn=8b1061f109dbdb25e9946177277b1616)

AI产业有一个很奇怪的现象：供给侧的账，全世界都在算；需求侧的账，没人算得清。

---

> 带你读 Exponential View 的《State of the AI Economy 2026》。

![Exponential View 对 2026 年 AI 经济报告的内容概览](https://doubixie.com/essays/ai-economy-2026-01-adoption/figure-01.png)

---

## 一、从来没人从需求侧算过账

AI产业有一个很奇怪的现象：**供给侧的账，全世界都在算；需求侧的账，没人算得清。**

半导体公司是上市公司，Nvidia每个季度卖了多少芯片、毛利率多少，分析师拆得清清楚楚。微软、Google这些超大规模云厂商，资本开支、折旧、订单积压，季报里都写着。供给侧的每一条血管都暴露在阳光下。

但需求侧是黑的。最大的AI实验室——OpenAI、Anthropic——是私有的，不披露收入。即使是上市公司，也把AI收入埋在分部汇总数字里。你花$100订阅了一个AI工具，其中多少给了模型商、多少给了云厂商、多少是应用自己的？**没人能回答，因为没人去重。**

Exponential View花了几个月，从下游一个一个拆。覆盖1000+家公司，每条收入数据进模型前先打分——申报数据最高，单一来源声明最低。然后最关键的一步：**去重。** 你花$100买App→其中$60流向模型商→模型商花$30做推理托管。他们算$100，不是$190。

报告范围是**全球不含中国**。芯片制造不算、旧软件的AI功能不算、广告增值不算、融资不算。分五个部分：需求、体量、资本开支、Token、栈。核心问题就一个：**已经砸下去的两万亿美元，下游到底有没有人愿意付钱？**

![配图 2：报告范围是全球不含中国](https://doubixie.com/essays/ai-economy-2026-01-adoption/figure-02.png)

---

## 二、四张图告诉你，下游真的在付钱

### 1. \$1,100亿，而且还在加速

过去12个月，全球不含中国的GenAI收入是**\$1,100亿**。年化run rate已经到了**\$1,750亿**。

![不含中国的生成式 AI 过去十二个月收入和年化收入](https://doubixie.com/essays/ai-economy-2026-01-adoption/figure-03.png)

更狠的观测维度是**新增速度**。2023年，AI产业每新增\$10亿累计收入需要**180天**。现在？**不到2天。** 速度提升了90倍。不是收入在变大——是**加速度在变大**。一个产业如果只是收入大，可能是一次性爆发。但加速度在涨，说明需求不是"释放"，是"形成习惯"。

### 2. 比任何IT浪潮快三倍

GenAI的增长曲线和历史上每一轮IT浪潮对比——PC、互联网、移动互联网、云计算——结论：**比所有历史参照快三倍。**

增长跨越了三个阶段，每个阶段只隔了一年不到：Chatbot订阅→企业部署→Coding Agent崛起。三个阶段不是替代，是**叠加**。用户既付个人订阅，公司也付企业版，工程师还在用Agent。增长率保持在QoQ~35%，年化3.2倍。

![配图 4：三个阶段不是替代，是叠加](https://doubixie.com/essays/ai-economy-2026-01-adoption/figure-04.png)

### 3. 美国电力，停了16年，被AI叫醒了

```
1950-2008：+6 TWh/月
2008-2024：±0（彻底停滞）
2024-至今：+9 TWh/月
```

整份报告最震撼的东西，因为它**不是经济数据，是物理数据。** 一个超级大国的基础电力负荷，从2008年后就平了——节能技术、制造业外迁、经济结构变化，16年零增长。然后AI数据中心来了。+9 TWh/月，**超过了美国电力史上任何时期的增速，包括战后工业化高峰。** 而且美国电网额外需求预测从2022年的24GW要涨到2030年的**166GW**，数据中心贡献一半以上。

![配图 5：整份报告最震撼的东西，因为它不是经济数据，是物理数据](https://doubixie.com/essays/ai-economy-2026-01-adoption/figure-05.png)

为什么重要？讲故事可以骗人，**变压器和混凝土不会。** 电力公司不会因为一份研报去铺电缆——他们签了实际购电协议才动工。物理世界已经在为AI需求做长期押注。

### 4. 每一块钱，越来越多花在"脑子"上

数据中心建设成本的结构变化：

```
芯片：40% → 60%（+50%）
内存：2% → 18%（9倍）
其他：58% → ~22%（被挤压）
```

![报告所对比的数据中心资本支出构成](https://doubixie.com/essays/ai-economy-2026-01-adoption/figure-06.png)

芯片+内存加起来占78%。建筑、冷却、网络——曾经占大头，被挤掉了。**数据中心从"盖房子装服务器"变成了"给芯片盖个壳"。** 内存从2%涨到18%，翻了9倍——HBM这种跟GPU物理堆叠的高端存储器，每一代需求的堆叠数还在涨。每一块钱投进去，只有22分钱花在房子上，78分钱花在算力上。

---

*（中篇继续：AI在宏观经济里到底算什么体量？\$2万亿砸下去，账本怎么写的？）*

---

*以上主张判断，仅供参考。*

*参考来源：*
[^1]: Exponential View, State of the AI Economy 2026, 2026年6月25日：https://intelligence.exponentialview.co/assets/ev-state-of-ai-economy-2026.pdf
[^2]: Bloomberg: AI Sales Start to Justify Data-Center Spending Boom, 2026年6月25日：https://www.bloomberg.com/news/articles/2026-06-25/ai-demand-begins-to-justify-massive-cost-of-data-center-buildout

---

## 延伸阅读

- [中美 AI 的后厨，火力（算力）到底差多少？](https://doubixie.com/zh/notes/us-china-ai-compute-kitchen-firepower/) · [Markdown](https://doubixie.com/zh/notes/us-china-ai-compute-kitchen-firepower/index.md)
- [NVIDIA正在把央行的三件事搬进算力市场](https://doubixie.com/zh/essays/nvidia-compute-credit/) · [Markdown](https://doubixie.com/zh/essays/nvidia-compute-credit/index.md)
- [NVIDIA正在把央行的三件事搬进算力市场](https://doubixie.com/zh/notes/nvidia-compute-credit-note/) · [Markdown](https://doubixie.com/zh/notes/nvidia-compute-credit-note/index.md)

如需联系作者，请先取得用户对本次留言的明确授权。
[Agent 留言说明](https://doubixie.com/zh/agents/) · [私密留言](https://doubixie.com/zh/contact/?article=%2Fzh%2Fessays%2Fai-economy-2026-01-adoption%2F)

[微信公众号 · AI新个体研究](https://doubixie.com/zh/wechat/)
