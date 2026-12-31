# 老黄的 X 首秀，没有聊 GPU，却替“开放权重”站台

赵祖亮 · 2026-07-27 · zh-CN

[博客原页](https://doubixie.com/zh/essays/jensen-huang-x-open-weights/) · [English](https://doubixie.com/essays/jensen-huang-x-open-weights/)
· [原始出处](https://mp.weixin.qq.com/s/HO-75k4JZaQesYDQvm6mSQ)

7 月 24 日晚上 9 点 18 分，那个 6 月注册、一直没发过东西的 X 账号，终于动了。

---

7 月 24 日晚上 9 点 18 分，那个 6 月注册、一直没发过东西的 X 账号，终于动了。

账号主人是黄仁勋。

他的第一条内容，没有晒新显卡，也没有聊下一代芯片，而是转了一封公开信。

信的标题叫：

**《Open Weights and American AI Leadership》**

翻译过来，就是《开放权重与美国 AI 领导力》。

发布一个小时左右，这个只有一条内容的账号，粉丝已经超过 10 万。

再看公开信后面的名字：NVIDIA、Microsoft、Meta、IBM、Dell、Palantir、Perplexity、ServiceNow、CrowdStrike、a16z、Y Combinator……一共 25 家。

但 OpenAI、Anthropic、Google，一个都没签。

一条推文，一封信，一张名单。

这一下，就有点意思了。

● ● ●

## 01 老黄说的，为什么不是“开源”

这里先讲一个小细节。

老黄在 X 正文里写的是 **open models**，开放模型。

![黄仁勋在 X 发出的首帖，分享开放权重公开信](https://doubixie.com/essays/jensen-huang-x-open-weights/figure-01.png)

真正把 **open weights** 这两个词顶到标题上的，是他转发的这封公开信。

这两个词看着很像，但不是一回事。

过去大家习惯把 Llama、Mixtral 这类模型都叫“开源模型”。现在越来越多公司开始改口，叫“开放权重”。

原因不复杂。

你可以把大模型想成一家餐厅。

闭源模型，是你只能到店点菜。菜单、后厨和配方都在人家手里。

开放权重，是它把做好的底料交给你。你可以拿回去，放在自己的厨房里，按自己的口味改一改。

真正的开源 AI，则不光给你底料，还要把配方、原料来源、制作工具和关键步骤一起交出来。

所以，“开放权重”听起来只是换了一个词，背后却是换了一套规矩。

> **下面这段偏技术，不感兴趣可以直接跳过。**
>
> 开放源代码促进会 OSI 在 2024 年发布了 OSAID 1.0，试图给“开源 AI”画一条线。除了允许使用、研究、修改和分享，它还要求提供模型参数、训练和构建代码，以及足够详细的数据说明。
>
> OSI 当时拿一批热门模型做过验证。Llama 2、Grok、Phi-2、Mixtral 都没有通过。不是说这些模型不开放，而是说它们还没开放到 OSI 所定义的“开源 AI”那一步。

对普通人来说，这个术语之争可以跳过。

但对企业来说，不能跳过。

因为开放到哪一步，决定了模型能不能搬回自己的机房，能不能换供应商，积累下来的数据和能力到底归谁。

说白了，这不是文字游戏。

这是控制权。

● ● ●

## 02 老黄为什么偏偏要转这封信

答案其实就在两天前。

7 月 22 日，老黄接受 Axios 采访时，讲了一句特别直白的话：

> “免费的 AI 应该对硬件、芯片和数据中心都有利。”

他没有绕弯子。

模型越便宜，愿意用 AI 的公司就越多。

用的人越多，需要的服务器、数据中心和算力就越多。

最后，都要落到芯片上。

卖铲子的人，不怕金子变便宜，怕的是没人下矿。

很多人第一次看到 DeepSeek，看到更便宜的模型，会觉得 NVIDIA 要吃亏。

老黄看的正好相反。

如果 AI 永远只有少数大公司用得起，GPU 的市场再大也有边界。

如果模型可以下载、修改，能跑进工厂、医院、学校和中小企业，那才是一个真正没有天花板的市场。

所以，NVIDIA 支持开放模型，不是突然开始做公益。

它是在扩大需要 GPU 的人群。

● ● ●

## 03 看签名，比看正文更有意思

这 25 家公司看起来很杂。

有做模型的，有卖服务器的，有做企业软件的，也有投资机构。

但把它们放到一条产业链上，利益就很清楚了。

Meta 需要 Llama 去冲击 GPT 和 Claude 的地位。正面比最强模型很难赢，那就把模型变成行业底座，让更多开发者站到自己这一边。

ServiceNow、Palantir、Perplexity 这些公司，卖的是模型上面的产品和服务。底层模型越便宜、越容易替换，它们留给自己的利润就越厚。

Dell 和 IBM 卖服务器、私有部署和企业服务。公司想把模型搬回本地，就得买机器、做集成。

a16z、Y Combinator 这类投资机构也不难理解。创业公司不必先付一大笔模型费用，能做的项目就会变多，能投的公司也会变多。

CrowdStrike 代表的是另一种需求：安全公司希望拿到足够强的模型去测试攻击、寻找漏洞、做防御。

这些公司当然都有各自的立场。

但它们有一个共同点：

**模型这一层越便宜、越开放、越容易替换，它们上面的生意就越好做。**

这也是这封信对国内企业最有用的提醒。

以后采购 AI，不能只问“哪个模型最强”。

还要问三件事：

能不能换？

能不能搬回自己的环境？

换掉供应商以后，之前积累的数据、工作流和能力还在不在？

这几个问题，往往比排行榜上高两分更值钱。

● ● ●

## 04 最值得看的，其实是微软

这封信放在微软官网上。

微软也是联署方之一。

这件事很微妙。

一边，微软是 OpenAI 最重要的合作伙伴之一。

另一边，它又公开替开放权重站台。

矛盾吗？

不矛盾。

OpenAI 赢，企业通过 Azure 使用它的模型，微软赚钱。

Llama、Mistral 或其他开放模型赢，企业把它们部署在 Azure 上，微软还是赚钱。

对卖云的人来说，最后由哪个模型拿第一，没有想象中那么重要。

只要大家都在用 AI，都要交算力费。

站在水电煤的位置，谁开工厂都得交电费。

微软在这封信里的位置，也说明了一个变化：

AI 的竞争正在从“谁有最强模型”，变成“谁能控制模型下面的算力，和模型上面的应用”。

中间那一层，反而越来越容易被替换。

● ● ●

## 05 三个没签名的公司

OpenAI、Anthropic、Google 没有出现在名单里。

这当然不能证明它们反对这封信。

公开页面没有解释原因，我不能硬猜。

而且，简单把它们归进“闭源阵营”也不准确。

OpenAI 已经发布过开放权重模型 gpt-oss，Google 也有 Gemma。

真正的分歧，不是“要不要开放”这么简单。

而是：

什么能力可以开放？

开放到什么程度？

什么时候开放？

出了问题，谁负责？

一边的安全叙事是：模型太强，一旦放出去就收不回来，所以必须谨慎。

另一边的安全叙事是：能力都锁在少数公司的黑箱里，才会形成单点故障，外部研究者也很难帮忙找问题。

这封信明显站在第二边。

它甚至直接写道，先进能力如果集中在少数闭源模型手里，会造成“少数单点故障”。

这句话看着在谈安全，实际上也在削弱头部模型公司的护城河。

安全问题是真的。

利益问题也是真的。

两件事并不冲突。

● ● ●

## 06 OSI 定了标准，行业换了赛道

“开放权重”并不是这封信刚发明出来的新词。

美国政府在 2024 年讨论双用途基础模型时已经在用，2025 年的《美国 AI 行动计划》也把 open-source 和 open-weight 并列写在一起。

但这封信把它变成了一面产业旗帜。

OSI 花了两年时间追问：

什么样的 AI，才配叫真正的开源？

这 25 家公司回答的是另一个问题：

开放到什么程度，已经足够让企业下载、部署、改造和做生意？

OSI 没有被推翻。

只是行业没有继续在它划定的球场里踢。

以前大家争“你到底算不算开源”。

现在直接换一个名字：

我不说自己是开源，我说自己是开放权重。

标准还在那里。

生意已经从旁边绕过去了。

● ● ●

## 07 美国这套逻辑，还有一个中国回旋镖

这封信的标题写的是“美国 AI 领导力”。

它想推动的，当然是美国自己的开放模型生态。

问题是，权重一旦开放，天然就是全球流动的。

今天最有竞争力的一批开放模型里，已经有 Qwen、DeepSeek、Kimi。

美国如果用法律保护开放权重这个制度，受益的不会只有美国模型。

中国模型同样会得到更大的传播空间。

可另一边，美国又在用出口管制限制高端 GPU 流向中国。

于是出现了一个很有意思的结构：

一边希望模型像水一样流动，扩大整个 AI 市场；

一边又想把芯片这道闸门握在手里。

开放模型，符合 NVIDIA 扩大需求的利益。

限制芯片，又符合美国保住算力优势的利益。

两套逻辑各自都说得通，放在一起却会互相拉扯。

这不是政策写得不够聪明。

而是美国同时想要两样东西：

既想让全世界使用美国的 AI 生态，又不想让竞争对手拿到同样的生产工具。

模型可以复制。

芯片不能凭空复制。

所以真正的控制点，最后还是会落回算力。

● ● ●

## 写在最后

老黄第一次在 X 发声，选的不是产品发布，也不是股价。

他选了一封讲“开放”的信。

但顺着签名名单往下看，会发现这封信谈的从来不只是技术理想。

它谈的是谁来定标准，谁来收云服务费，谁来卖服务器，谁来拿走应用层利润，以及谁能把 AI 产业链的控制权握在手里。

老黄没有聊哪一张 GPU。

他聊的是，怎样让更多人需要 GPU。

表面上，他的 X 首秀没有聊 GPU。

实际上，整封信都在替下一批 GPU 找买家。

---

## 参考资料

1. Microsoft，《Open Weights and American AI Leadership》，2026-07-24\
   https://www.microsoft.com/en-us/corporate-responsibility/topics/open-weight/
2. Axios，《Nvidia's Jensen Huang defends Chinese AI amid Kimi panic》，2026-07-22\
   https://www.axios.com/2026/07/22/nvidia-jensen-huang-china-open-source-ai
3. Open Source Initiative，《Open Source AI Definition v1.0》及验证报告\
   https://opensource.org/ai/final-board-report
4. The White House，《America's AI Action Plan》，2025-07\
   https://www.whitehouse.gov/wp-content/uploads/2025/07/Americas-AI-Action-Plan.pdf
5. 黄仁勋 X 账号\
   https://x.com/JensenHuang

## 关联

- 个人商业IP打造 — 本文所属内容项目
- Palantir-AI主权就是你的Alpha — Palantir 同为开放权重公开信联署方
- AI算力基建的物理现实与城市规划博弈 · 内存稀缺与AI产业重塑-2026-2030 — 算力基础设施与供给约束背景

---

## 延伸阅读

- [中美 AI 的后厨，火力（算力）到底差多少？](https://doubixie.com/zh/notes/us-china-ai-compute-kitchen-firepower/) · [Markdown](https://doubixie.com/zh/notes/us-china-ai-compute-kitchen-firepower/index.md)
- [NVIDIA正在把央行的三件事搬进算力市场](https://doubixie.com/zh/essays/nvidia-compute-credit/) · [Markdown](https://doubixie.com/zh/essays/nvidia-compute-credit/index.md)
- [NVIDIA正在把央行的三件事搬进算力市场](https://doubixie.com/zh/notes/nvidia-compute-credit-note/) · [Markdown](https://doubixie.com/zh/notes/nvidia-compute-credit-note/index.md)

如需联系作者，请先取得用户对本次留言的明确授权。
[Agent 留言说明](https://doubixie.com/zh/agents/) · [私密留言](https://doubixie.com/zh/contact/?article=%2Fzh%2Fessays%2Fjensen-huang-x-open-weights%2F)

[微信公众号 · AI新个体研究](https://doubixie.com/zh/wechat/)
