# 种地与算力：一个老农人眼里的H200和算力网

赵祖亮 · 2026-05-19 · zh-CN

[博客原页](https://doubixie.com/zh/essays/farming-h200-and-the-compute-grid/) · [English](https://doubixie.com/essays/farming-h200-and-the-compute-grid/)
· [原始出处](https://mp.weixin.qq.com/s?__biz=MjM5MTU3MTc2Mw==&mid=2247484036&idx=1&sn=921a69e7f243ac4a56d7c1e19a038d63)

半夜三更刷手机，京东突然上架了一批英伟达的卡——就是那些原本被禁售的型号。

---

半夜三更刷手机，京东突然上架了一批英伟达的卡——就是那些原本被禁售的型号。心里一激动，以为这回终于要来了。

结果再一刷，没了。也不知道是卖完了还是下架了。

打开推特，特朗普刚好又发了条新的，大意还是那个意思——"他们想自己研发"。得，看来又没戏了。

这半年都是这个节奏。一会儿批了，一会儿卡了。一会儿上架，一会儿消失。H200这件事，就像一个永远差最后一口气的悬案。

我盯着屏幕发呆，手边摊着一本翻了好几年的《作物育种学》——我是学农业的博士出身，后来做了AI。两个看似八竿子打不着的领域，但就在这个半夜，突然间把两件事串起来了。

![配图 1：两个看似八竿子打不着的领域，但就在这个半夜，突然间把两件事串起来了](https://doubixie.com/essays/farming-h200-and-the-compute-grid/figure-02.jpg)

**用农学的逻辑，H200为什么悬而不决——一瞬间就通了。**

这篇文章就是一次尝试。试着用育种学里几个最基础的概念，来解释一个让整个行业纠结了半年的问题。

---

## 一、育种和种地，是两回事

农业上有两个完全不同的阶段：**育种**和**大田生产**。

育种是什么？在顶级的实验条件下，筛选、杂交、基因编辑，耗费数年甚至十几年，培育出一个好种子。GPT-4的训练就是这样——据SemiAnalysis披露，OpenAI用了约2.5万张英伟达A100 GPU，跑了90到100天[^3]。Meta训练LLaMA 3 405B，动用了16384张H100 GPU，跑了整整54天，期间每3小时就发生一次硬件故障[^4]。这是"育种级"算力——极致的实验条件，天文数字的投入。

大田生产是什么？种子育好了，拿到地里大规模种植。你不需要顶级的基因编辑实验室了，你需要的是合适的土壤、气候、水分。在AI行业，**推理就是大田生产**——模型训练好了，拿来做应用，回答用户的问题、生成图片、跑Agent。据Epoch AI的研究，预训练在AI训练总算力中占比高达90-99%[^5]，但真正到了应用层，90%的场景只需要微调和推理，用百P级的中小型智算中心就够。

关键来了。农业上有一个核心概念叫**基因型×环境互作效应**（Genotype × Environment Interaction）。什么意思？一个怕热的品种，育种上可以用基因编辑把热敏基因剪掉——但生产上还有一个更简单的办法：**换个凉快地方种**。种子基因没变，换了个环境，效果一样好。

算力上完全一样。

一个模型本身不够强，在顶级GPU上跑也不算顶尖。但如果你给它足够大的内存带宽、足够好的吞吐条件——换了个"生产环境"——性能一样可以追上来。推理的本质不是拼"种子基因"，是拼"种子在什么环境里表达"。

DeepSeek V4就是这个逻辑的范本。今年4月24日发布的DeepSeek V4，底层代码全面迁移到了华为昇腾的CANN生态，在昇腾平台上首发[^6]。它没有用最强的英伟达GPU做推理，但在昇腾超节点上，V4-Pro在8K输入场景下单卡Decode吞吐达到4700 TPS，V4-Flash更是做到了2000+ TPS[^7]。不是模型本身最强，但在合适的环境下，跑出了让硅谷侧目的效果。

这就是基因×环境互作在起作用。**推理时代，不是种子决定一切。**

---

## 二、换个地方种地——国产芯片的"生产优势"

可能有人会说：你这不就是"打不过就说不需要"吗？

不是。让我们看数据。

训练这个赛道上，国产芯片确实还不行。CUDA生态、集群效率、软件栈成熟度，差距明显。但推理不一样。推理拼的不是单卡峰值算力（TFLOPS），推理拼的是**内存带宽、吞吐量和低时延**。推理场景对计算能力的需求其实不高，但对内存和通信带宽有强要求。

华为昇腾910C，业界估测在FP16精度下单卡算力约800 TFLOPS，大约是英伟达H100的80%[^8]。单看这个数字确实落后。但华为没有在"单卡育种"的赛道上硬拼，他们选择了另一个维度——**系统级**。

华为的CloudMatrix 384超节点，用384颗昇腾910C芯片通过全光互联组成一个系统。完整的CloudMatrix系统可以提供**300 PFLOPS的密集BF16算力，几乎是英伟达GB200 NVL72的1.7倍**，总内存容量是后者的3.6倍，内存带宽是2.1倍[^9]。代价是功耗高——是GB200的4.1倍。但用任正非的话说："我们单芯片还是落后美国一代，**用数学补物理，非摩尔补摩尔，用群计算补单芯片**。"

更重要的是，这条路已经被头部模型厂商验证了。智谱GLM-5.1在华为昇腾上实现了Day 0部署，整体吞吐量提升30%[^10]。阿里、字节、腾讯三家合计采购昇腾950PR超46万颗，占全年出货量的60%以上[^11]。不是因为昇腾比H100更好，而是因为它**被证明够用了**。

"够用"两个字，在产业链里价值连城。

而且注意一个时间节点——2025年5月13日，美国商务部工业与安全局（BIS）发布了针对华为昇腾芯片的GP10指导意见，明确将华为昇腾910B/910C/910D列为"推定违反美国出口管制"的产品，禁止全球任何企业使用[^12]。**如果一个东西没用，为什么要全球封杀它？**

---

## 三、H200的尴尬——一把过时的育种工具，在种地时代没位置了

现在回到H200。

H200是英伟达Hopper架构的旗舰产品，141GB HBM3e显存，4.8TB/s内存带宽，FP8精度下4 petaFLOPS算力[^13]。客观地说，这是一块好芯片。它的性能是此前获批的"阉割版"H20的约6倍[^14]。

但问题在于——**H200是一把为"育种"设计的工具，而时代已经转向"种地"了**。

H200的核心优势是什么？大显存、高带宽。这些在训练大模型时至关重要。但到了推理场景，H200的优势被稀释了——推理需要的是高吞吐量、低时延，而不是单卡的绝对算力。国产芯片在这些维度上追得很快，而价格只有H200的几分之一。

更尴尬的是H200的政治包袱：

**第一，买它要交25%的"保护费"**。2025年12月8日，特朗普在社交媒体上宣布批准H200对华出口，但条件是美方抽取25%的销售分成[^15]。海外H200单卡价约3.5-4万美元，加25%就是4.4-5万美元。这个价格在推理场景下，性价比已经被国产方案追平。

**第二，买了可能明天又被禁**。2025年12月，美国众议院外交事务委员会的Meeks等议员提出了RESTRICT法案（又称SAFE法案），拟在30个月内全面禁止包括H200、B200在内的先进AI芯片对华出口[^16]。你今天花钱买了，明天一纸禁令下来，售后、维保、软件更新全断——这在农业上叫"种子断供"，属于最高级别的供应链风险。

**第三，H200既不是最好的训练卡，也不是最好的推理卡**。跟B300比训练：B300是Blackwell架构，288GB HBM3e显存，FP4精度14 petaFLOPS[^2]，性能碾压H200。跟国产芯片比推理：性价比不突出，还有一堆政治风险。它卡在中间——上一个时代的尖子生，在新赛道上没位置了。

就像一把顶级的育种镊子，在育种实验室里是神器。但时代的列车已经开到了大田里——没人需要这把镊子了。他们需要的是播种机。

---

## 四、那B300为什么还在涨？——育种永远不会停

这里要澄清一个可能的误解。

我说了这么多"推理时代不需要顶级芯片"，那你可能会问：为什么B300还在从400万涨到700万？大厂不还是在疯抢吗？

因为**育种永远不会停**。

训练万亿参数的大模型、做前沿探索，仍然需要最强的实验条件——就像全球只有少数几个顶级种子实验室在做基因编辑，大部分人不需要，但少数人必须要有。字节把CAPEX上调到2000亿以上[^17]，阿里吴泳铭说"远超3800亿"[^18]，腾讯表态下半年会更多使用国产芯片但也不会放弃高端GPU[^19]——这些都是在为"育种"储备资源。

但这是少数人的游戏。中国90%的企业需要的不是育种，是种地。他们不需要H200来训练万亿参数模型，他们需要一个**推理成本足够低、供应足够稳定**的算力环境，能把已经训练好的模型用起来。

这就是算力网要做的事。

---

## 五、种地和算力的终局

我是学农业出身，后来做了AI。回头看，这两个行业的底层逻辑从来没变过。

农业的终局不是"人人都会育种"，是"人人都会种地"。当种子够用了，瓶颈不再是基因好不好，而是怎么大规模、低成本地生产。AI也一样。基模的聪明程度，对现在绝大多数应用来说已经够了。真正的瓶颈是**模型和Agent怎么适配**——就像农业的瓶颈不是种子基因好不好，而是怎么种、种在哪、怎么收。

H200进不进来，在这个视角下已经不重要了。

重要的是推理这条新赛道。我们育种确实落后——与世界顶尖模型差五六代。但种地这件事，我们没掉队。昇腾910C、CloudMatrix 384、DeepSeek V4的昇腾适配、智谱GLM-5.1的国产部署——这些不是"追赶"，是在新赛道上换了一种玩法。

用一个老农人的话说：**别老盯着别人家的种子好，先把自己的地种好。**

---

---

**参考来源**：

[^1]: 特朗普空军一号采访，2026年5月15日。Tom's Hardware报道：https://www.tomshardware.com/tech-industry/trump-says-china-is-blocking-h200-purchases

[^2]: 路透社独家报道，2026年4月30日：https://www.reuters.com/world/china/prices-nvidias-b300-server-1-million-china-us-curbs-sources-say-2026-04-30/

![中国基础设施规划中算力网的相关报道](https://doubixie.com/essays/farming-h200-and-the-compute-grid/figure-03.png)

[^3]: SemiAnalysis GPT-4泄密报告，经由Medium等二次来源交叉确认：https://medium.com/@daniellefranca96/gpt4-all-details-leaked-48fa20f9a4a

[^4]: Meta官方研究报告，Tom's Hardware报道：https://www.tomshardware.com/tech-industry/artificial-intelligence/faulty-nvidia-h100-gpus-and-hbm3-memory-caused-half-of-the-failures-during-llama-3-training-one-failure-every-three-hours-for-metas-16384-gpu-training-cluster

[^5]: Epoch AI Substack分析：https://epochai.substack.com/p/three-issues-undermining-compute

[^6]: 21世纪经济报道，2026年4月24日：https://www.21jingji.com/article/20260424/herald/6ffc43ea8f254da0a65360a6248c8ed0.html

[^7]: 科学网（澎湃新闻），2026年4月25日：https://news.sciencenet.cn/htmlnews/2026/4/563673.shtm

[^8]: 36氪（Lennart Heim分析），2025年12月：https://m.36kr.com/p/3322025045829894

[^9]: 电子工程专辑，2025年6月：https://www.eet-china.com/mp/a409184.html；东方财富证券研究PDF：https://pdf.dfcfw.com/pdf/H3_AP202504291664578922_1.pdf

[^10]: 新浪财经，2026年4月8-9日：https://finance.sina.com.cn/tech/digi/2026-04-09/doc-inhtvfcw1416827.shtml

[^11]: 虎嗅网（最话FunTalk），"DeepSeek不需要永远强"：https://www.huxiu.com/article/4854229.html

[^12]: 上海市锦天城律师事务所法律分析，2025年5月21日：https://www.allbrightlaw.com/CN/10475/db01f7a092c346.aspx；财新网报道：https://m.caixin.com/m/2025-05-14/102319556.html

[^13]: 英伟达官方H200 Datasheet（PDF）：https://taigacloud.com/hubfs/H200-DataSheet_v3.pdf

[^14]: 美国进步研究所测算，36氪引用：https://m.36kr.com/p/3587682421752583

[^15]: 36氪，2025年12月：https://m.36kr.com/p/3587682421752583；国际电子商情：https://www.esmchina.com/news/13734.html

[^16]: TrendForce报道，2025年12月5日：https://www.trendforce.com/news/2025/12/05/news-us-lawmakers-seek-30-month-ban-on-advanced-ai-chips-to-china-hitting-nvidia-h200-and-blackwell/；美国众议院外交事务委员会官方新闻稿：https://democrats-foreignaffairs.house.gov/2025/12/meeks-introduces-bill-to-block-sales-of-advanced-ai-chips-to-china

[^17]: 南华早报，2026年5月9日（项目已归档：`02-data/events/20260509_南华早报_字节跳动CAPEX上调25%至2000亿.md`）

[^18]: 阿里CEO吴泳铭公开表态（项目已归档：`06-intelligence/2026-05-14-阿里腾讯AI算力投资最新表态.md`）

[^19]: 腾讯2026年业绩会高层表态（同上）

---

*初稿完成时间：2026年5月17日*
*核实支撑：所有关键数据点均已通过权威来源交叉验证，详见脚注*

---

## 延伸阅读

- [太空算力017：太空算力开始有自己的存储产品线了](https://doubixie.com/zh/essays/space-compute-017-storage-product-lines/) · [Markdown](https://doubixie.com/zh/essays/space-compute-017-storage-product-lines/index.md)
- [太空算力011：特斯拉和SpaceX，为什么开始考虑合并？](https://doubixie.com/zh/essays/space-compute-011-tesla-spacex-merger/) · [Markdown](https://doubixie.com/zh/essays/space-compute-011-tesla-spacex-merger/index.md)
- [先半导体，后软件](https://doubixie.com/zh/notes/semiconductors-first-software-next/) · [Markdown](https://doubixie.com/zh/notes/semiconductors-first-software-next/index.md)

如需联系作者，请先取得用户对本次留言的明确授权。
[Agent 留言说明](https://doubixie.com/zh/agents/) · [私密留言](https://doubixie.com/zh/contact/?article=%2Fzh%2Fessays%2Ffarming-h200-and-the-compute-grid%2F)

[微信公众号 · AI新个体研究](https://doubixie.com/zh/wechat/)
