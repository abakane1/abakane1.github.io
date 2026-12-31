# 深入浅出高质量数据集（4）：高质量数据到底卡在哪一截？

赵祖亮 · 2026-12-12 · zh-CN

[博客原页](https://doubixie.com/zh/essays/high-quality-datasets-04-where-the-bottleneck-lies/) · [English](https://doubixie.com/essays/high-quality-datasets-04-where-the-bottleneck-lies/)
· [原始出处](https://mp.weixin.qq.com/s/WR181P66RA3LCmj2vEBjcD3UFFG03v6jDF5b1aQDK68iF8jW6BQ3Ig7iCEtsDdL8Na0TYENE9og)
· [专题导读](https://doubixie.com/zh/topics/data-quality/)

算力能按卡型和卡时租，模型推理能按词元试用；可真要把模型放进医院、电厂或机器人里干活，最卡人的从来不是有没有数据，而是怎么把隐性经验变成模型学得进、合规用得了的数据。

---

> 算力能按卡型和卡时租，模型推理能按词元试用，不少通用训练数据也已经能按统一规格下载复用。可真要把模型放进医院、电厂或机器人里干活，最卡人的从来不是“有没有数据”，而是怎么把人教人都费劲的隐性经验，变成模型学得进、合规用得了的数据。

你好，我是赵祖亮。

高质量数据集思考良多，但是久久无法动笔，问题多于解法，但是想着还是要写一写。

算力越来越容易按卡型和卡时租用，模型推理也能按词元先试一批请求，轮到高质量数据集，到底卡在哪一截？

不少人一提数据难，第一反应还是“买不到”“没清洗”“格式不统一”。但这话放在今天，其实已经不完全对。

有些训练数据早就能按统一规格下载，甚至能成批造出来反复用。真正卡住模型落地的，是越过通用底座之后的那几步。

● ● ●

先看一些比较成功的领域。

做通用语言模型的团队，现在不少可以直接按各数据集的访问与许可条件，复用已经公开的通用语料。

Hugging Face 在 2024 年 6 月公开的论文预印本里，记录了怎样从 96 批 Common Crawl 网页快照提取正文、按规则过滤去重，做成约 15 万亿词元的 FineWeb；团队又用模型生成教育质量评分样例训练分类器，筛出约 1.3 万亿词元的 FineWeb-Edu 教育子集。[1] 下游团队可以按分片直接下载，数据卡列明 ODC-By 1.0 许可，同时提示遵守 Common Crawl 的上游使用条款。[2]

国内也有类似底座。据国家数据局 2025 年 10 月公布的案例，智源等机构建设的 CCI 中文互联网语料库当时已开源四个系列、七份数据，总量约 37 T，涵盖通用文本与合成推理语料。[3]

![智源等机构建设的 CCI 中文互联网语料库长思维链合成流程](https://doubixie.com/essays/high-quality-datasets-04-where-the-bottleneck-lies/figure-01.png)

*智源等机构建设的 CCI 中文互联网语料库。国家数据局 2025 年 10 月 10 日发布的案例原图，展示长思维链合成流程。四个系列、七份数据和约 37 T 均为申报方披露的系列累计口径。*

数学推理微调数据甚至走通了大规模合成。

NVIDIA 的 OpenMathInstruct-2 以 GSM8K 和 MATH 训练材料等为种子，用 Llama 3.1 405B Instruct 生成新题和多种解法：先排查与测试集重复或同义改写的题目，原有种子题按标准答案筛选，合成新题则每题采样 32 份解答、用多数投票定出参考答案，最终公开了约 1,400 万个题目—解答对，数据卡标注 CC BY 4.0 许可。[4, 5] 按论文摘要，用这套数据微调 Llama 3.1 8B Base 后，微调版在 MATH 测试中拿到 67.8%，比 Llama 3.1 8B Instruct 对照（51.9%）高出 15.9 个百分点。[4]

![OpenMathInstruct-2 论文图 1：微调数据量与 MATH 测试准确率](https://doubixie.com/essays/high-quality-datasets-04-where-the-bottleneck-lies/figure-02.png)

*OpenMathInstruct-2 论文图 1。NVIDIA，arXiv v2，2024 年 10 月 5 日。横轴为微调数据量，纵轴为 MATH 测试准确率。蓝线为用该数据微调的版本，虚线为 Llama 3.1 8B Instruct 对照。*

这两类数据能成批造出来、被不同团队拿去复用，各有各的抓手：通用语料靠规则过滤和模型打分批量筛出底子；数学题则胜在答案好核对，原题能对标准答案，合成新题也能靠多份解法投票筛选。在通用语言和这类数学推理任务上，开源底座和合成数据已经省掉了大量重复劳动。

● ● ●

一旦离开纯文本和答案好核对的题目，走进工厂、医院或机器人现场，情况立刻就变了。

第一道现实，是高质量数据集并不是一劳永逸的“万能药”。

哪怕把数据整理成统一格式、拿去训出了一版效果不错的模型，换一台设备、换一种工况，模型依然可能水土不服。这在技术上叫迁移学习（Transfer Learning）的泛化边界。

2023 年 10 月首发的 Open X-Embodiment 项目，由 21 家机构联合汇聚了 22 种机器人的逾 100 万条真机轨迹。团队把数据统一整理成同一种格式，选出代表性相机视角、统一画面分辨率，再把机械臂末端动作粗对齐成统一规格的七维数值——但两台机器的相机角度、坐标系，以及绝对位置、相对位置或速度的表达，仍随原硬件而变。论文报告的具体共同训练混合物，用到了其中九种操作本体。[6]

![Open X-Embodiment 项目数据集总览](https://doubixie.com/essays/high-quality-datasets-04-where-the-bottleneck-lies/figure-03.png)

*Open X-Embodiment 项目数据集总览。Open X-Embodiment Collaboration 论文图 1，arXiv v9，2025 年 5 月 14 日。22 种机器人及轨迹属于整个汇编数据集，共同训练子集见正文。*

测试结果很有意思。在论文的分布内测试里，五个数据较少的测试域中，混训的 RT-1-X 有四个超过了该域原有的专用方法；到了数据较充足的 Google Robot 6 项技能（RT-1 测试任务）上，同架构混训版成功率是 73%，本体单训版是 92%。另混入了原有视觉语言数据、容量更大的 RT-2-X 在同一项测试中做到 91%。[6]

![Open X-Embodiment 论文表 I：单训与混训模型成功率对照](https://doubixie.com/essays/high-quality-datasets-04-where-the-bottleneck-lies/figure-04.png)

*Open X-Embodiment 论文表 I。Open X-Embodiment Collaboration，arXiv v9，2025 年 5 月 14 日。最右列为 Google Robot 的六项分布内测试技能，对照单训与混训模型的成功率。*

同一批跨本体数据能不能帮上忙，会随着场景、训练配比和模型本身变化；连同域混训都如此，真把模型放到上线后的新设备、新工况里，也有掉链子的风险。

比换个场景就掉链子更硬的，是第二道关口：怎么把“人教人都费劲的隐性经验”，翻译成“模型看得懂的数据”。

拿临床超声诊断来说。一张单帧图像往往给不出结论，一份超声报告常常要综合多幅甚至几十幅切面，不同设备的输出格式也不尽相同。老医生扫一眼就知道该切哪个角度、哪几幅图连起来看才有问题，这种隐性判断，平时带徒弟、人教人都要磨上好几年。

要把它变成模型能学的数据，得拆成极细的工程。

华中科技大学 2026 年 9 月公开报道披露，武汉协和医院的超声视觉语言基础模型 UltraUnion，预训练使用了约 2.45 亿张图像，并介绍了同批临床资料里的近 200 万份报告，以及报道时团队正在推进的甲状腺等专科训练。[7]

![武汉协和医院团队的超声影像研究](https://doubixie.com/essays/high-quality-datasets-04-where-the-bottleneck-lies/figure-05.png)

*武汉协和医院团队的超声影像研究。华中科技大学国际医学中心 2026 年 9 月 3 日报道原图。约 2.45 亿张图像和近 200 万份报告为报道所述两年临床资料口径，专科训练当时仍在推进。*

国家数据局 2025 年 10 月的案例还披露，项目通过一套多维标注流程标注了超过 45 万幅图像：AI 先初筛，两名医生分别独立盲审，意见出现分歧时再由专家终审仲裁。[8]

这种“把专家判断写下来”的工程量，在评测集上看得更直观。

2025 年 5 月，OpenAI 发布医疗对话评测基准 HealthBench，专门用来评估模型在给定上下文下给出的医疗回复。这套评测集包含 5,000 个单轮或多轮临床对话情境，由 262 名有执业经历的医生参与制作评分细则，累计 48,562 条不同细则——多数是针对单题编写的，也包含 34 条经医生复核后复用的共识细则。[9, 10]

细则具体到模型有没有补问足以改变判断的关键信息、回答遗漏哪一句该扣分，每条权重全由医生制定，团队还对医生标注做持续审核与不合格筛选，最后再由模型评分器按这些规则打分。[10] 一张影像可以按统一格式交付，可落到具体病种，还是得由真正懂这个病的人把判断标准一条条抠出来。

![HealthBench 论文图 1 评分面板局部](https://doubixie.com/essays/high-quality-datasets-04-where-the-bottleneck-lies/figure-06.png)

*HealthBench 论文图 1 评分面板局部。OpenAI，2025 年 5 月。左列为评分细则，中列为分值，右列为示例回答是否满足该条细则。*

当你费尽气力攒下了一批宝贵的行业经验，真要往模型里用的时候，又会卡进一道两难夹缝。

直接拿去重新训练或微调模型，门槛并不低——少量样本到底能不能见效，要看目标任务、底座能力和微调方式；如果样本覆盖不够或配比没调好，几百条精贵经验未必推得动效果，弄不好还会伤到模型原有的通用能力。

那退一步，不改模型本身，改成外挂知识库（RAG）随时去查呢？查个规章、对个型号确实方便，可真落到日常干活上，痛点很快会冒出来：需要查知识库时，就得先查索引、捞出相关条文再拼给模型看，模型并没有把这些东西内化成自己的经验。多了一道检索开销不说，能不能答对还得看有没有找准片段、文档里有没有把现场判断写明白。

算力能租，模型能调，数据也攒了一堆，结果却卡在中间：怎么整理出一份量级承受得住、模型真正学得进、合规上又用得了的数据？

● ● ●

话说到这儿，并不意味着行业只出了个题目、完全没有办法。顺着这几年真进过模型的案例往下看，跑在前面的机构其实已经摸出了四条比较实在的路。

第一条，不要一家家从零单干，能共用的先凑在一起建。通用文字底子可以按许可条件先用 FineWeb、CCI 这类现成公开语料，不必每家都从零爬起；到了医疗这类单个机构根本攒不够量的行业，就由牵头方把几十家单位汇到一起。

国家数据局案例汇编原件披露，上海申康把 37 家上海三甲医院的 CT、MR、DR 等影像汇到同一个项目，覆盖 24 类疾病，统一清洗、脱敏，再经“两标一审”标注质控，建成 46 万例训练数据和 4.4 万例金标准测试数据；官方案例列举了放疗靶区自动勾画、冠脉血流计算、肺栓塞智能分诊、乳腺癌早筛等模型应用验证。[11, 12]

![上海申康医疗影像案例汇编摘取](https://doubixie.com/essays/high-quality-datasets-04-where-the-bottleneck-lies/figure-07.png)

*上海申康医疗影像案例。国家数据局案例汇编第 1–2 页跨页摘取，上海市城市数字化转型应用促进中心于 2026 年 4 月 14 日转载。训练集与金标准测试集按病例计数，数字和授权机制为项目披露。*

第二条，别让专家什么都标，机器先干粗活，人只做最难的那一小撮。既然全都塞进训练成本高、只靠外挂检索又容易受限于查找效果和开销，一种越来越常见的分工是把活拆开：常变的条文和事实留着随时查，核心判断经验则想办法沉淀进模型训练或评测。具体操作上，往往先用机器辅助筛选和初标，把大量常规粗活先滤一遍，再按任务需要由人工复核，把最容易认错、最有分歧的难例留给行家拍板。

国家数据局 2025 年 11 月发布的中国华电案例（由南京南自信息技术有限公司申报），覆盖风、光、水、火发电逾 150 类场景，申报方披露积累了 400 万张以上的标注图像数据，并另建了大型转动设备声纹识别数据集，用于巡检、安全管控及多模态微调。[13]

![中国华电发电智能巡检与安全管控数据集架构](https://doubixie.com/essays/high-quality-datasets-04-where-the-bottleneck-lies/figure-08.png)

*中国华电发电智能巡检与安全管控数据集架构。国家数据局 2025 年 11 月 11 日发布的案例原图，南京南自信息技术有限公司申报。超过 400 万张为标注图像数，声纹数据另列。*

这套做法里最见功夫的一步，不是把常规巡检照片越堆越多，而是让大模型和小模型同时看同一批图，专门揪出小模型拿不准的例子，再结合真实故障去补破损、开裂、漏油这类少见样本，并在多模态应用里融合声纹和领域知识。[13] 武汉协和的“机器先初筛、两名医生各自盲审、意见打架再请专家拍板”，也是让机器先扛一部分粗活、专家重点盯复核与仲裁。[8]

第三条，凡是答案好核对、或者能靠规则和多解投票筛选的活，尽量让机器成批生成再过滤。像前面提到的数学推理任务，拿少量好题当引子，让大模型生成新题和多种解法，原题核对答案、新题用多份解答投票筛选，就能把人力成本压下来。[4]

第四条，敏感数据带不走，就干脆别打包卖，让模型上门来学。医院的片子、企业的生产记录涉及隐私和合规，交付前得先弄清授权和使用范围。上海申康的做法是换个思路：在训练平台上搭好线上沙箱、线下安全空间和存证，按公开的交付原则，提供授权训练环境，让拿到授权的模型在划定环境里调用影像训练，原始影像则留在规定的范围里。[11, 12]

● ● ●

但，从这几个公开案例看，距离“像买算力、调模型一样顺畅地用上高质量数据”，其实还差三道没彻底破局的关口。

第一道，离开数学、代码这类好核对答案的场景后，把隐性经验提炼成数据，很大程度上仍像手工作坊。哪怕部分龙头企业已经摸出了自己的标注规范和治理流程，这些公开案例也还没展示出脱离业务与模型复合人员、就能低成本复制的标准流水线。

第二道，“持续补新难例”的商业闭环还没跑透。靠财政专项和行业链主，咬咬牙能砸出第一版高质量数据集；但模型上线后总会不断撞上新设备、新缺陷和新工况。项目验收之后，谁来长期出钱养着专家团队盯错题、持续更新版本？至少在这些公开案例里，都还没有披露长期预算、付费方和续费情况。

第三道，“模型进域训完之后，利益怎么分”还缺少一本公认的账。安全沙箱提供了授权训练环境，但这些公开案例里并没有交代训完的模型怎么出域、各方如何分账，也未见大规模复购与通行的定价机制。

总的来说，算力标准化、模型商品化之后，高质量数据真正卡住的，从来不是把存量文件洗干净、挂上目录那么简单。

而且肉眼可见的是，这是一个苦活。

真要让模型在一家医院、一座电厂或一台机器人里稳定干活，最后比拼的，还是谁能把最难翻译的现场经验、持续补齐难例的机制，以及算得清账的交付规则，真正跑成闭环。

道阻且长，行则将至。

*延伸阅读：[深入浅出高质量数据集（1）：认识四对概念](https://doubixie.com/zh/essays/high-quality-datasets-01-four-distinctions/) · [深入浅出高质量数据集（2）：理数据不难，转化才难](https://doubixie.com/zh/essays/high-quality-datasets-02-transformation/) · [深入浅出高质量数据集（3）：高质量，到底谁说了算？](https://doubixie.com/zh/essays/high-quality-datasets-03-who-decides/)。*

## 资料来源

1. Hugging Face（Guilherme Penedo 等），《The FineWeb Datasets: Decanting the Web for the Finest Text Data at Scale》，arXiv 2406.17557，2024 年 6 月 25 日。https://arxiv.org/html/2406.17557
2. Hugging Face，FineWeb 官方数据卡（含 ODC-By 1.0 数据许可、更新记录及 Common Crawl 使用条款说明）。https://huggingface.co/datasets/HuggingFaceFW/fineweb
3. 国家数据局，高质量数据集典型案例（智源等 CCI 中文互联网语料库，申报方披露口径），2025 年 10 月 10 日。https://www.nda.gov.cn/sjj/ywpd/szkjyjcss/1010/20251010184420955142789_pc.html
4. NVIDIA（Shubham Toshniwal 等），《OpenMathInstruct-2: Accelerating AI for Math with Massive Open-Source Instruction Data》，ICLR 2025（arXiv 2410.01560，2024 年 10 月 2 日首发）。https://arxiv.org/html/2410.01560
5. NVIDIA，OpenMathInstruct-2 官方数据卡（含 CC BY 4.0 许可及规模说明）。https://huggingface.co/datasets/nvidia/OpenMathInstruct-2
6. Open X-Embodiment Collaboration，《Open X-Embodiment: Robotic Learning Datasets and RT-X Models》，arXiv 2310.08864 v9（2023 年 10 月 13 日首发，2025 年 5 月 14 日更新）。https://arxiv.org/html/2310.08864v9
7. 华中科技大学国际创新医学中心，UltraUnion 超声视觉语言基础模型及训练数据公开报道（参与机构口径），2026 年 9 月 3 日。https://imc.hust.edu.cn/info/1015/1863.htm
8. 国家数据局，武汉协和医院超声高质量数据集与基础模型典型案例（申报方披露口径），2025 年 10 月 21 日。https://www.nda.gov.cn/sjj/ywpd/szkjyjcss/1021/20251021105526062661762_pc.html
9. OpenAI，《Introducing HealthBench》，2025 年 5 月 12 日。https://openai.com/index/healthbench/
10. OpenAI（Rahul K. Arora 等），《HealthBench: Evaluating Large Language Models Towards Improved Human Health》技术论文，2025 年 5 月。https://cdn.openai.com/pdf/bd7a39d5-9e9f-47b3-903c-8b847ca650c7/healthbench_paper.pdf
11. 国家数据局，医疗场景高质量数据集案例汇编原件（上海申康医疗影像数据训练与验证案例，申报方披露口径）。https://www.nda.gov.cn/sjj/ywpd/zcgh/0214/ff808081-9b5e8626-019c-59a346c6-0800.pdf#page=1
12. 上海市城市数字化转型应用促进中心转载国家数据局上海申康医疗影像案例，2026 年 4 月 14 日。https://dt.sheitc.sh.gov.cn/cms/cjdxal2t1/2763.jhtml
13. 国家数据局，中国华电发电智能巡检与安全管控高质量数据集典型案例（申报方披露口径），2025 年 11 月 11 日。https://www.nda.gov.cn/sjj/ywpd/szkjyjcss/1111/20251111150100490708437_pc.html

---

## 延伸阅读

- [深入浅出高质量数据集（3）：高质量，到底谁说了算？](https://doubixie.com/zh/essays/high-quality-datasets-03-who-decides/) · [Markdown](https://doubixie.com/zh/essays/high-quality-datasets-03-who-decides/index.md)
- [深入浅出高质量数据集（2）：理数据不难，转化才难](https://doubixie.com/zh/essays/high-quality-datasets-02-transformation/) · [Markdown](https://doubixie.com/zh/essays/high-quality-datasets-02-transformation/index.md)
- [人人都在谈“世界模型”，但他们谈的不是同一个世界](https://doubixie.com/zh/essays/which-world-does-your-world-model-model/) · [Markdown](https://doubixie.com/zh/essays/which-world-does-your-world-model-model/index.md)

[订阅本专题 · RSS](https://doubixie.com/zh/topics/data-quality/rss.xml)

如需联系作者，请先取得用户对本次留言的明确授权。
[Agent 留言说明](https://doubixie.com/zh/agents/) · [私密留言](https://doubixie.com/zh/contact/?article=%2Fzh%2Fessays%2Fhigh-quality-datasets-04-where-the-bottleneck-lies%2F)

[微信公众号 · AI新个体研究](https://doubixie.com/zh/wechat/)
