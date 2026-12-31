# NVIDIA正在把央行的三件事搬进算力市场

赵祖亮 · 2026-08-14 · zh-CN

[博客原页](https://doubixie.com/zh/essays/nvidia-compute-credit/) · [English](https://doubixie.com/essays/nvidia-compute-credit/)
· [原始出处](https://mp.weixin.qq.com/s/s-SUSRr1QkCPah0R-q-upw)

它们准备共同建立一批算力融资平台，长期动员超过5000亿美元第三方资本，用来建设AI基础设施。

---

8月10日，NVIDIA拉来了六家公司。

Apollo、BlackRock、Blackstone、Brookfield、Goldman Sachs、KKR。

它们准备共同建立一批算力融资平台，长期动员超过5000亿美元第三方资本，用来建设AI基础设施。

先把这个数字说准确。

不是5000亿美元已经到账，也不是NVIDIA自己掏出5000亿美元。六方目前签署的是合作备忘录，最终协议还没有完成。

金融机构也不会闭着眼睛放贷。每一个项目的客户是谁、利用率有多高、现金流能不能还债、设备最后还值多少钱，都要单独审核。

所以，我一开始把它理解成一件并不复杂的事：

AI数据中心太贵，很多客户买不起GPU，NVIDIA帮它们找钱。

但继续往下看，Goldman Sachs说了一句话：

> 我们很期待创造一个由NVIDIA算力支撑的信贷市场。

这一下，就有点意思了。

它说的不是再成立一只基金，也不是多借一点钱。

而是让NVIDIA算力成为信用的底层资产。

换句话说，金融机构以后可以拿一座NVIDIA AI Factory的设备、租约和未来收入做判断，决定要不要借钱、能借多少、利率是多少。

事情走到这里，NVIDIA做的就不只是卖GPU了。

它开始碰一套信用体系最核心的三个问题：

1. 什么资产可以抵押？
2. 谁可以获得流动性？
3. 如果资产跌价，谁来兜底？

这三件事，过去通常是央行和金融体系在做。

现在，NVIDIA正在把它们搬进算力市场。

● ● ●

## 01 第一件事：定义什么算力可以抵押

金融机构一直愿意给数据中心融资。

土地、厂房、电力设施、长期租约，都比较容易算清楚。

GPU不一样。

它更新太快了。

H100还没有完全折旧，Blackwell已经开始交付；Blackwell的订单还在排队，Rubin又进入了下一轮建设计划。

今天花大价钱买回来的GPU，五年以后还值多少钱？

如果客户经营不下去，设备还能卖给谁？

这是算力融资里最难回答的两个问题。

NVIDIA现在给出的答案是：

不要把它看成一块芯片。

要把GPU、网络、CUDA、系统软件、AI框架、开发者生态和客户需求绑在一起，看成一座完整的AI Factory。

这座工厂不只服务一个客户。

一个模型不训练了，可以换另一个模型。

训练需求下降了，可以转去做推理。

原来的云厂商经营不下去，也可以把算力转给另一家云厂商或运营者。

NVIDIA在官方公告里用了两个词：

**fungible，具有可替代性。**

**transferable，可以转移。**

这两个词很金融。

金融机构不要求一块GPU永远不过时。

它们更关心的是，原来的客户还不上钱时，有没有下一位客户愿意接手，有没有一个足够大的二手市场支撑残值。

NVIDIA还拿A100举例。

A100在2020年发布。六年以后，它仍然被用于训练、微调、推理和高性能计算。部分客户还在签多年期容量合同，经济寿命可能接近十年。

H100的租赁价格也被拿来证明这一点。

NVIDIA引用的数据称，一年期H100租赁价格从2025年10月的每GPU小时约1.70美元，上升到2026年3月的约2.35美元。

这些数据能说明旧GPU仍然有人使用。

但不能由此直接推出，所有GPU都能保值，更不能证明未来十年的租金不会下降。

NVIDIA每年都要向市场证明新一代芯片比上一代更快、更省电，同时又要让金融机构相信上一代芯片不会迅速失去价值。

这两件事本身就有一点矛盾。

它现在的解决办法，是把GPU放进CUDA生态里。

芯片会旧，生态里对算力的需求可以继续找新的出口。

说白了，金融机构表面上抵押的是GPU。

真正相信的，是NVIDIA有能力为这批GPU找到下一份工作。

● ● ●

## 02 第二件事：决定流动性流向哪里

六家金融机构建立的，不是一个面向所有芯片和所有数据中心的公共资金池。

官方公告写得很清楚。

这些平台要服务的是NVIDIA生态中的AI实验室、企业和AI云厂商，帮助它们建设NVIDIA DSX AI Factory。

这就出现了一层很容易被忽略的关系。

过去，NVIDIA决定生产多少GPU，先把GPU交给谁。

现在，它还开始影响哪些客户更容易获得长期资本。

一家AI云厂商，手里有客户、有电力、有数据中心规划，但没有足够的钱买GPU。

过去，它只能依靠股权融资、银行贷款或者几家云厂商的长期订单。

现在，它可以进入NVIDIA和这些资本机构共同搭建的融资平台。

金融机构负责审核客户、需求、利用率和现金流。

NVIDIA负责提供技术架构、客户生态，以及对设备残值的解释。

两边接在一起，资本就可以进入。

资本进入以后，AI云厂商购买NVIDIA的GPU、网络和软件，建设新的AI Factory。

算力投入使用，产生Token和云服务收入。

这些收入用来偿还债务。

还款记录和设备残值又可以支撑下一轮融资。

于是，钱开始沿着一条固定的路线循环：

> 长期资本进入 → 建设NVIDIA AI Factory → 出售算力和Token服务 → 产生现金流 → 偿还融资 → 建设下一批算力。

NVIDIA并不需要亲自拿出全部资金。

只要金融机构愿意认可NVIDIA算力，一块GPU就可以撬动更多保险资金、私募信贷和基础设施资本。

这就是信用创造。

它不是凭空变出钱。

而是同样一笔资本，因为有了抵押品、现金流和信用支持，可以提前变成更多今天的购买力。

以前NVIDIA控制的是GPU分配。

现在，GPU和金融体系接上以后，它开始影响算力背后的资本分配。

谁更容易获得长期资金，谁就更容易建成下一座AI工厂。

算力竞争也由“谁能买到卡”，进入“谁能得到信用”。

● ● ●

## 03 第三件事：资产跌价时，谁来兜底

只靠一套资产故事，还不足以让金融机构放心。

AI云厂商的客户可能违约。

GPU租金可能下降。

下一代芯片也可能让旧设备的经济性突然变差。

黄仁勋随后发布的说明文章里，出现了一个很关键的数字：

在部分项目中，NVIDIA可能提供最高25%的残值支持，具体项目单独评估。

这里需要讲准确一点。

NVIDIA正式新闻稿没有写出25%这个比例，六家机构的最终协议也还没有完成。

所以现在不能把它写成一项已经覆盖5000亿美元融资的统一担保。

更准确的说法是，NVIDIA已经明确表示，愿意在部分项目中拿出自己的信用，帮助金融机构承担一部分残值风险。

这就不一样了。

如果一批GPU原来预计五年后还能卖100亿元，最后只值60亿元，谁来承担中间的差额？

过去主要是设备所有者和贷款机构承担。

有了残值支持以后，NVIDIA也可能进入这条风险链。

这并不是NVIDIA第一次往前走。

7月1日，NVIDIA已经公布过一套面向AI云厂商的新模式。

云厂商采购NVIDIA基础设施，为AI公司和企业提供算力服务；NVIDIA除了获得正常的产品销售收入，还会从受支持算力产生的云收入中分成。

这套模式里还有一个词：

**credit support，信用支持。**

也就是说，NVIDIA一边卖设备，一边帮助客户获得设备；设备投入运营以后，它还从收入中继续分成。

如果算力卖得好，NVIDIA多拿一份收益。

如果融资端不相信GPU的残值，NVIDIA再提供一部分信用支持。

这套关系已经不太像普通的设备销售。

更像是：

NVIDIA先把GPU变成资产，再把资产接入资本，最后用自己的信用维护这套资产的融资能力。

● ● ●

## 04 NVIDIA为什么愿意做这件事

从客户的角度看，这套平台解决的是“没钱买GPU”的问题。

从金融机构的角度看，它增加了一类可以获得长期现金流的基础设施资产。

那NVIDIA得到什么？

最直接的当然是GPU销量。

但不只是销量。

一座AI Factory建起来，需要的不只是GPU，还包括NVIDIA的网络、系统软件和整套技术架构。

客户一旦进入CUDA生态，以后迁移模型、替换硬件和更换运营平台的成本都会提高。

如果采用收入分成模式，NVIDIA还可以从云服务收入中继续拿钱。

它可能同时获得：

1. 硬件销售收入。
2. 软件和生态锁定。
3. 云服务收入分成。
4. 对AI云厂商的股权收益。
5. 以及融资扩张带来的下一轮GPU需求。

所以这5000亿美元最重要的地方，不是NVIDIA自己有了多少钱。

而是它试图让外部资本替自己放大市场。

以前，一家客户有100亿美元，只能买100亿美元的设备。

现在，如果这些设备能够抵押、未来收入能够预测、NVIDIA又愿意提供部分残值支持，客户就可能用同样的自有资金撬动更多长期融资。

信用扩张以后，今天可以买下的GPU就变多了。

NVIDIA卖出去的，不再只是一块芯片。

还有一种获得资本的能力。

● ● ●

## 05 这为什么像央行

这里需要先说明一下。NVIDIA当然不是央行，但是很像算力央行。

它不能发行法定货币，不能设定基准利率，也没有公共机构的强制力。

六家金融机构仍然会独立审核项目。它们有权拒绝贷款，也有权重新评估GPU的残值。

5000亿美元目前也只是“计划长期动员”的规模，不是已经募集完成的基金。

但如果不拘泥于名称，只看它正在做的事情，会发现三层关系已经出现了。

第一层，定义抵押品。

NVIDIA正在告诉金融机构，什么样的AI Factory具有通用性、可转移性和长期残值，可以进入信用体系。

第二层，提供流动性。

它把自己的客户、技术架构和六家长期资本机构接在一起，让一部分原本拿不到低成本资金的AI公司可以建设更多算力。

第三层，参与兜底。

通过信用支持、算力购买和残值支持，NVIDIA开始承担一部分原本完全留在下游的风险。

央行不只是印钱。

它还要定义哪些资产可以获得信用，流动性应该进入哪里，以及市场不愿意接盘时有没有人站出来。

NVIDIA正在把这三件事搬进算力市场。

过去，它控制的是算力的生产资料。

GPU生产多少，先给谁，跑在什么软件生态里，都离不开它。

现在，它开始参与控制算力的信用创造。

什么算力可以被资本认可。

哪些客户能够获得长期融资。

GPU的残值由谁维护。

这才是这次5000亿美元计划最值得看的变化。

● ● ●

## 写在最后

这套模式当然可能成功。

如果AI应用继续增加，Token需求能够消化新增算力，GPU保持较高利用率，金融机构就会把算力当成电力、通信和交通一样的长期基础设施。

更多资本进入，更多AI Factory建成，单位Token成本下降，又会带来更多应用。

循环可以自己转起来。

但它也可能走向另一边。

如果终端收入没有跟上建设速度，客户只是依靠新融资购买更多GPU，那么NVIDIA创造的就不是稳定的算力信用，而是一套供应商融资循环。

设备卖出去了。

收入确认了。

债务和残值风险却留在AI云厂商、融资平台和提供担保的人手里。

等GPU租金下降、客户违约或者新一代芯片加速替代，金融机构会重新计算这些设备到底值多少钱。

到那时，NVIDIA的身份会发生一次真正的检验。

市场愿意给钱时，建立融资平台并不难。

难的是市场不愿意继续给钱时，NVIDIA还愿不愿意接住。

那可能才是它最像“算力央行”的时刻。

---

## 参考来源

**01**

[NVIDIA：NVIDIA Partners With Apollo, BlackRock, Blackstone, Brookfield, Goldman Sachs and KKR to Establish AI Compute Infrastructure Financing Platforms to Mobilize Over \$500 Billion of Third-Party Capital](https://nvidianews.nvidia.com/news/nvidia-partners-with-apollo-blackrock-blackstone-brookfield-goldman-sachs-and-kkr-to-establish-ai-compute-infrastructure-financing-platforms-to-mobilize-over-500-billion-of-third-party-capital)，2026年8月10日。

**02**

黄仁勋：《NVIDIA AI Factory Compute Is Becoming an Investable Asset Class》，2026年8月10日。

**03**

[NVIDIA：NVIDIA Unlocks AI Compute at Scale, Inviting Partners to Power the AI Infrastructure Buildout](https://blogs.nvidia.com/blog/nvidia-unlocks-ai-compute-at-scale-capital-partners-to-power-ai-infrastructure-buildout/)，2026年7月1日。

**04**

[Apollo：Apollo Backs \$5.4 Billion Valor and xAI Data Center Compute Infrastructure Transaction With \$3.5 Billion Capital Solution](https://ir.apollo.com/news-events/press-releases/detail/599/apollo-backs-5-4-billion-valor-and-xai-data-center-compute)，2026年1月7日。

---

## 延伸阅读

- [NVIDIA正在把央行的三件事搬进算力市场](https://doubixie.com/zh/notes/nvidia-compute-credit-note/) · [Markdown](https://doubixie.com/zh/notes/nvidia-compute-credit-note/index.md)
- [中美 AI 的后厨，火力（算力）到底差多少？](https://doubixie.com/zh/notes/us-china-ai-compute-kitchen-firepower/) · [Markdown](https://doubixie.com/zh/notes/us-china-ai-compute-kitchen-firepower/index.md)
- [换做你，你怎么选？](https://doubixie.com/zh/notes/what-would-you-do-after-the-founder-leaves/) · [Markdown](https://doubixie.com/zh/notes/what-would-you-do-after-the-founder-leaves/index.md)

如需联系作者，请先取得用户对本次留言的明确授权。
[Agent 留言说明](https://doubixie.com/zh/agents/) · [私密留言](https://doubixie.com/zh/contact/?article=%2Fzh%2Fessays%2Fnvidia-compute-credit%2F)

[微信公众号 · AI新个体研究](https://doubixie.com/zh/wechat/)
