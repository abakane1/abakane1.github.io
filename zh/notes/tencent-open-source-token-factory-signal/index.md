# 腾讯这次开源，为什么对词元工厂很有意义？

> 此中文版本据英文版重构。

赵祖亮 · 2026-11-29 · zh-CN

[博客原页](https://doubixie.com/zh/notes/tencent-open-source-token-factory-signal/) · [English](https://doubixie.com/notes/tencent-open-source-token-factory-signal/)
· [原始出处](https://mp.weixin.qq.com/s/WR181P66RA3LCmj2vEBjcD3UFFGC8WB3y8l23R86GbEwxBQW4e6GF9DhZFIG6BB97k9QR1UM3lo)

腾讯开源了大模型推理加速框架 DFly2 和工具 AngelSpec。长文档、多步智能体任务可以跑得快一些，也少花些算力。

---

腾讯开源了大模型推理加速框架 DFly2 和工具 AngelSpec。长文档、多步智能体任务可以跑得快一些，也少花些算力。

让我留心的是它选了给谁做加速。除了自家的混元，腾讯还把 DeepSeek-V4.1-Flash 和 GLM-5.3-Flash 的加速权重训练好、公开了，谁都可以部署。国内团队相互帮忙并非第一次。2026 年 6 月 DeepSeek 开源 DeepSpec 时也支持了 Qwen，底层推理库更是早就互相借力。

这次直接瞄准企业在生产中使用的千亿参数级模型，给的是训练好的权重。外部运营者省去为加速重新研发和训练的开销，可以把组件放进正在承接流量的环境。

放在词元工厂里看，意义就出来了。地方智算中心原先卖机柜和电，想转而卖标准化词元。它们擅长建机房、找便宜绿电、运维和合规交付。下游买家在意延迟和单价。一度电能跑出多少词元，很大程度上在推理优化。上游如果只在自家云里用最快的做法，中游很难有利润，容易又退回去租机柜卖电。

把加速组件放到公开的推理底座上，中游才有空间做好自己擅长的活：算绿电成本、在多个模型间调度、把制造、金融、政务里的工作做扎实。上游继续拼模型能力，中游用电和芯片供出便宜、可靠的词元，下游按量买。大家才各有一笔能算得过来的账。

---

## 延伸阅读

- [开源要赢，为什么 Token 一定要有个基准价？](https://doubixie.com/zh/essays/why-open-source-ai-needs-a-benchmark-token-price/) · [Markdown](https://doubixie.com/zh/essays/why-open-source-ai-needs-a-benchmark-token-price/index.md)
- [离 Token 的 “指导价” 不远了](https://doubixie.com/zh/notes/token-reference-prices-are-getting-closer/) · [Markdown](https://doubixie.com/zh/notes/token-reference-prices-are-getting-closer/index.md)
- [采购词元其实不难，难的是最后怎么衡量成效](https://doubixie.com/zh/essays/buying-tokens-is-easy-measuring-results-is-hard/) · [Markdown](https://doubixie.com/zh/essays/buying-tokens-is-easy-measuring-results-is-hard/index.md)

如需联系作者，请先取得用户对本次留言的明确授权。
[Agent 留言说明](https://doubixie.com/zh/agents/) · [私密留言](https://doubixie.com/zh/contact/?article=%2Fzh%2Fnotes%2Ftencent-open-source-token-factory-signal%2F)

[微信公众号 · AI新个体研究](https://doubixie.com/zh/wechat/)
