# Token，是不是该有个指导价？

赵祖亮 · 2026-06-28 · zh-CN

[博客原页](https://doubixie.com/zh/essays/should-tokens-have-a-reference-price/) · [English](https://doubixie.com/essays/should-tokens-have-a-reference-price/)
· [原始出处](https://mp.weixin.qq.com/s?__biz=MjM5MTU3MTc2Mw==&mid=2247484632&idx=1&sn=0957fcbb37ce3609ee2419b25c394b42)

但真正的原因藏在价格里——token便宜到可以随便循环了。

---

## 一、从Loop的火爆说起

Loop Engineering最近为什么这么火？

![循环工程让智能体反复执行一组步骤的示意图](https://doubixie.com/essays/should-tokens-have-a-reference-price/figure-01.jpg)

表面上看，是架构精巧、体验流畅。但真正的原因藏在价格里——**token便宜到可以随便循环了。**

今天的DeepSeek V4 Flash每百万token输出只要0.28美元，Gemini 2.5 Flash约0.60美元，开源的Llama 3.2 3B在第三方平台上输入价更是低到0.05美元。一个购物Agent调用上百次模型——比价、查评论、算折扣、模拟搭配——反复循环，总成本不到一块钱。

**不需要精心设计每一步。直接让它跑，让它试，让它自己找到最优解。** Agent随便折腾都承受得起。

Loop的火爆，本质上不是架构的胜利，**是token价格的胜利。**

这件事让我意识到一个问题：token价格太重要了。它不是孤立的价格数字——它在决定什么应用能出现、什么研究敢开展、什么生意能跑通。价格跌了1000倍，不只是省了钱，是打开了一千扇以前推不开的门。

而这个最重要的信号，居然没有一套标准的计量体系。**是时候该有个指导价了。**

我说的指导价，不是政府定一个价格——是定一把尺子。市场在这把尺子上自己标价。

## 二、Token和度电的差距，藏在哪

1度水电等于1度煤电，等于1度核电——都能烧开同样多的水。这是电力能成为基础设施的前提：**计量单位和能力输出彻底解耦。**

Token做不到。

1个GPT-5.5 Pro的token和1个Llama 3.2 3B的token，能力差距不是线性可比的。前者每百万token输出卖180美元，后者输入价0.05美元——同一个"token"这个名字下面，**能力差了几个数量级，价格差了三个数量级。**

这不是通胀，是市场在用价格行"能力鄙视链"：高端推理模型解决不确定的问题，便宜模型解决重复的问题，中间还夹着一层通用理解。它们各有各的客户，各有各的账本，谁也替不了谁，谁也看不透谁。

对企业来说，这就导致了一个尴尬的处境：做AI预算的时候，你没法像算电费一样做预决算。"1M token"这四个字，不同供应商嘴里说出来的，是完全不同的东西。

但反过来说，正因为token还没标准化，市场自发的价格分层反而暴露了大量信号。

## 三、价差不是噪声，是信号

把2026年上半年主流模型的定价摆出来看：

- **超高端** GPT-5.5 Pro：输入\$30/1M，输出\$180/1M —— 推理/代码
- **超高端** Claude Opus 4.7：输入\$5/1M，输出\$25/1M —— 推理/代码
- **中高端** GPT-5.5：输入\$5/1M，输出\$30/1M —— 通用理解
- **中高端** Claude Sonnet 4.6：输入\$3/1M，输出\$15/1M —— 通用理解
- **中端** DeepSeek V4 Pro：输入\$1.74/1M，输出\$3.48/1M —— 批量处理
- **性价比** DeepSeek V4 Flash：输入\$0.14/1M，输出\$0.28/1M —— Agent循环
- **性价比** Gemini 2.5 Flash：输入\$0.15/1M，输出\$0.60/1M —— Agent循环

**每一层的价差都在告诉你三件事：** 算力在往哪个方向集中，资本在哪个价位段加码，以及——谁在把能力-价格曲线压得更陡。

超高端和性价比之间的输出价差是 **\$180 vs $0.28，约643倍。** 如果追到开源端侧小模型的第三方托管价（Llama 3.2 3B输出约\$0.34/1M），差距超过500倍。这比任何行业的"高端-低端"价差都离谱。一辆奔驰S级和一辆五菱宏光的价差是20倍，一杯手冲精品和速溶咖啡的价差是10倍。几百倍的价差，说明这里面的"单位"根本不是一个东西。

市场已经在自发做能力等级划分。但这种划分还不够——因为每个模型厂商用不同的架构、不同的训练数据、不同的上下文窗口，计量口径本身就是乱的。**市场给出了价格信号，但没有给出比较基准。**

## 四、有为政府，有效市场

Token需不需要政府出手？纯市场定价行不行？

理论上行。电信流量就从政府定价走到了完全市场调节价——2014年5月之后，1GB多少钱政府不管了，三大运营商自己卷。Token也可以走这条路。但这里面有两个变量，token和电信不一样。

第一个是时间差：电信从政府定价到市场定价走了十几年，AI产业化等不起十几年。

第二个是中国特有的：**我们的模型生态以开源为主。** DeepSeek、Qwen、ChatGLM全线开源，这意味着token的供给端不是三家运营商，是成百上千个部署服务商。同一个DeepSeek V4，不同厂商的定价、计量方式、缓存策略各不相同。开源让供给更丰富——但让计价更混乱。

这不是坏事。恰恰相反：**开源生态越繁荣，对标准计量框架的需求越刚性。** 封闭生态里，OpenAI自己就是标准，它说1 token怎么算就怎么算。开源生态里，没有人有资格当这个"自己"——这时候，需要一个中立的规则制定者。不是替市场做选择，是让市场能正常做选择。

**有为政府的角色不是替代市场，是加速市场。**

具体来说，政府搭框架，市场填细节，协会定标准。三条线各跑各的：

**第一层，政府定规则。** 不是定"一个token多少钱"，是定"token交易的游戏规则"。发改委平移成本调查方法论，确定基准模型选型的原则、性能系数的计算方法、信息披露的底线要求。数据局建市场基础设施——让token从各家孤立的票变成能在统一市场里流通结算的东西。这些是只有政府能做的事：定义计量单位、强制信息披露、打通跨平台结算。就像当年不是政府发明了"GB"，但政府让所有人认了"GB"。

**第二层，行业协会定标准。** 具体到用哪个模型做基准、选哪些评测维度、权重怎么分配、系数多久更新一次——这些不该政府拍板，该交给中国人工智能产业发展联盟、信通院这类机构，组织模型厂商、用户企业、第三方评测机构一起讨论。政府不替行业做技术判断，但可以给一个时间表、一个协商机制。

**第三层，市场定价格。** 框架和标准就位之后，价格的事完全交给市场。OpenAI、Anthropic、Google、DeepSeek各凭本事卷——谁的模型好用又便宜，基准token性价比最高，企业就用谁的。政府不碰价格数字，只确保所有人算账用的是同一把尺子。

这套体系能干什么？四件事：

**能算账。** 企业做AI预算的时候，不用再纠结"买GPT-5.5 Pro还是DeepSeek"，可以直接说"今年AI预算是10亿基准token"。不同模型按系数折算，成本可比较、预算可归因。

**能比价。** 现在买token像去菜市场，每个摊位秤都不一样。信息披露标准就位后——输入输出结构、上下文消耗、缓存命中率——像手机话费账单一样透明。企业知道每一分钱花在哪了。

**能结算。** 跨平台token交易互认互通。不要求所有模型一样，但要求所有token能换算。就像当年各运营商之间不能互发短信，直到互联互通标准定下来——token现在就在那个"不能互发短信"的阶段。

**能投资。** 有了标准成本核算，资本才敢做规模化投资。现在投AI应用的钱，一大半都花在"搞清楚成本到底是多少"上。尺子一旦有了，投资决策的速度和规模都会上一个台阶。

---

回到开头：Loop能火，是因为token够便宜了。而token的价格信号之所以重要，是因为它在决定什么应用能出现、什么研究敢开展、什么生意能跑通。

电信的"GB"解决了流量的核算问题，让市场自己去卷价格。Token也一样——**没有标准计量单位，就没有标准成本核算，就没有规模化投资决策。**

这不是技术问题，是制度设计问题。电信资费改革花了十几年从政府定价走到市场定价。Token不需要走那么久——有为政府搭框架，有效市场跑起来，它可以直接跳到加速阶段。

谁先把这个"标准token"定下来，谁就拿到了AI产业化的入场券——不是给模型限价，是给所有人一把认的尺子。

---

*本文为个人主观判断，仅供参考。数据由AI协助整理。*

**参考来源**
- 模型定价数据：[PricePerToken](https://pricepertoken.com/)（实时LLM定价对比，300+模型）、[LM Market Cap](https://lmmarketcap.com/)（模型排行与定价追踪）
- DeepSeek V4定价详情：[DeepSeek官方定价页](https://platform.deepseek.com/api-docs/pricing)、[DeepSeek V4-Pro永久降价公告](https://www.ithome.com/0/954/188.htm)（IT之家，2026-05-22）
- 模型定价横向对比：[Claude Code实战400万Tokens：接入DeepSeek V4](https://www.cnblogs.com/uniqueDong/p/20202629)（博客园，2026-05-05，含多家定价交叉对比）
- Loop Engineering概念：[菜鸟教程-Loop Engineering](https://www.runoob.com/ai-agent/loop-engineering.html)、[腾讯云-Loop Engineering下一代Agent工程理念](https://cloud.tencent.com/developer/article/2696935)
- 电信资费市场化：工信部、发改委《关于电信业务资费实行市场调节价的通告》（工信部联通〔2014〕182号，2014年5月10日起施行）
- 国家数据局《关于推进行业高质量数据集建设行动的实施方案》（2026年6月）：[国家数据局官网](https://www.nda.gov.cn/sjj/zwgk/tzgg/0608/20260608172117399715004_pc.html)
- 发改委价格司职责：[ndrc.gov.cn](https://www.ndrc.gov.cn/fzggw/jgsj/jgs)

---

## 延伸阅读

- [Token工厂正在走进现实](https://doubixie.com/zh/essays/token-factories-are-getting-real/) · [Markdown](https://doubixie.com/zh/essays/token-factories-are-getting-real/index.md)
- [采购词元其实不难，难的是最后怎么衡量成效](https://doubixie.com/zh/essays/buying-tokens-is-easy-measuring-results-is-hard/) · [Markdown](https://doubixie.com/zh/essays/buying-tokens-is-easy-measuring-results-is-hard/index.md)
- [中美 AI 的后厨，火力（算力）到底差多少？](https://doubixie.com/zh/notes/us-china-ai-compute-kitchen-firepower/) · [Markdown](https://doubixie.com/zh/notes/us-china-ai-compute-kitchen-firepower/index.md)

如需联系作者，请先取得用户对本次留言的明确授权。
[Agent 留言说明](https://doubixie.com/zh/agents/) · [私密留言](https://doubixie.com/zh/contact/?article=%2Fzh%2Fessays%2Fshould-tokens-have-a-reference-price%2F)

[微信公众号 · AI新个体研究](https://doubixie.com/zh/wechat/)
