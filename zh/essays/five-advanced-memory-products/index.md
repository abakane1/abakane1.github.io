# 先进存力里被点名研发的五种新产品

赵祖亮 · 2026-09-20 · zh-CN

[博客原页](https://doubixie.com/zh/essays/five-advanced-memory-products/) · [English](https://doubixie.com/essays/five-advanced-memory-products/)
· [原始出处](https://mp.weixin.qq.com/s?__biz=MjM5MTU3MTc2Mw==&mid=2247485608&idx=1&sn=212598820084deea212f84d2232abf72)

上一篇聊“先进存力”，先进存力：五年规划为什么给存储单列一行看的是《信息通信行业发展“十五五”规划》。

---

上一篇聊“先进存力”，[先进存力：五年规划为什么给存储单列一行](https://mp.weixin.qq.com/s?__biz=MjM5MTU3MTc2Mw==&mid=2247485516&idx=1&sn=4b5c3f8b5ed3ffde0757456b47d93c0e&scene=21#wechat_redirect)看的是《信息通信行业发展“十五五”规划》。

这次翻到《电子信息制造业发展“十五五”规划》，又看见了这个词。

那就接着看看，这里写了什么。

在“存储技术与产品”这一段，原文是：

> **加快发展先进存力，推动以存强算、以存代算，提升分布式、超融合等存储系统的技术水平，完善分级分层数据存储架构及存储协议。突破智能分层存储、数据稀疏化优化、键值缓存等技术，研发高带宽闪存、高带宽内存、铁电存储器、阻变存储器、磁电存储器等新型存储产品。[1]

老规矩，先顺着动词往下读，前面是“推动”“提升”“完善”，接着是“突破”，最后落到“研发”，直接点出了五种新产品。

高带宽内存（HBM），聊的够多了，[三星把内存摞到了GPU头顶上，芯片的边界开始消失](https://mp.weixin.qq.com/s?__biz=MjM5MTU3MTc2Mw==&mid=2247485445&idx=1&sn=ad63aa0037806202b6f12b56aa40e66a&scene=21#wechat_redirect)

这次就不展开了。[2]

先看和它只差一个字母的HBF。

● ● ●

一、高宽带闪存（HBF）：想往计算芯片身边再靠一步

高带宽闪存，底子是NAND，也就是我们熟悉的固态硬盘所使用的主要存储介质。

想解决的问题是：资料越来越多，工作台又贵，能不能让资料库里的东西更快地参与计算？

这个想法，在大模型推理上找到了一个切入点。

训练模型时，要不断调整参数。

到了推理阶段，参数主要被反复读取，并不会随着每生成一个字就改写一遍。

但模型运行时产生的数据，情况又不同。比如为了避免重复计算，系统会保存一部分上下文的中间结果，叫作KV缓存。对话变长，缓存通常也会增长；生成答案时，还要不断读取和追加这些内容。[12]

都是模型要用的数据，参数和缓存，对存储的要求却不一样。

HBF瞄准的，首先是大容量、反复读取的参数。它希望保留NAND的容量与成本优势，再通过更高的并行度、堆叠和连接设计，提高数据送往计算芯片的速度。

Sandisk把它定位为HBM的补充。[3][4]

如果这条路线走通，就有机会让相对稳定的参数更多地放在HBF这一层，把珍贵的高速内存留给更适合它的数据。

具体怎么分，仍然要看模型和系统设计。

所以为什么HBF不能简单理解成“更快的SSD”。

普通SSD主要承担持久存储。HBF想进入的是靠近计算芯片、直接支撑推理的数据供给环节。它需要和计算芯片的接口、数据调度及软件一起设计，只把闪存颗粒做出来，还不够。

当然，闪存的物理限制不会因为换了名字就消失。

今年8月，SK海力士和Sandisk公布了首版HBF标准规格。这说明接口和生态正在往前推进，但规格发布，还不能算作大规模商业交付。[4]

HBF值得期待的地方，是它可能改变推理系统里“什么数据放在哪里”的安排。

● ● ●

二、铁电：断了电，也能记住刚才的状态

后面三种，都是一个目标：一颗芯片，究竟靠什么记住0和1？

也就是持久化

铁电存储利用的是材料内部的电极化状态。

可以粗略理解为，材料内部有可以被拨动的“小箭头”。朝一个方向，记为0；朝另一个方向，记为1。撤去电场后，状态还能保持，数据就留下来了。

有什么用？

比如，一台仪表需要不断记录读数，工业设备需要频繁保存关键状态。每次写入的数据不多，但要写得快、写得久，突然断电也要保得住。

传统铁电存储器FeRAM，就适合其中一些场景。英飞凌已有商业F-RAM产品。[5]

但从这类产品走向更高密度的存储，还有新的问题。把铁电材料放进晶体管、把存储单元进一步堆叠，都是另外的工程任务。imec在2026年发布的相关成果，也明确处在研究阶段。[6]

一种材料能用来存数据，与它能便宜地存下海量数据，中间还隔着制造这一关。

● ● ●

三、阻变：电阻的变化，也能留下记录

阻变存储，常见缩写是RRAM或ReRAM。

简单的理解：用高低不同的电阻状态，表示不同的数据。

在一类常见器件中，施加电压可以改变材料内部的导电通路。通路形成或断开，电阻跟着改变；再测量电阻，就能读出保存的状态。[7]

这类技术已经有产业应用。台积电2024年年报披露，40nm、28nm、22nm RRAM进入量产，面向物联网等领域的嵌入式存储。[8]

阻变还有一个更受关注的用途：存内计算。

普通计算要把数据从存储搬到计算单元。存内计算希望利用存储器件本身的特性，直接完成一部分运算，少搬一些数据。

例如，用电导表示权重，输入电压后，利用电流完成部分乘加运算。

听起来很巧，但要求也提高了。分清0和1，只需要可靠地区分状态；做计算，还要保证大量器件共同工作时的精度，处理器件之间的差异和相互扰动。[9]

因此，阻变存储虽然量产，但是离成熟还有距离。

● ● ●

四、磁电：这个名字，尤其需要拆开看

讲到磁电，得先认识一个相邻概念：磁阻存储器MRAM。

它利用磁性层的相对方向产生不同电阻，再通过读取电阻判断数据。可以把它粗略理解为，用磁性状态留下记录。

其中的STT-MRAM已经有商业产品。Everspin披露，IBM在FlashCore Module 4中采用了它的STT-MRAM，用于断电时保护关键数据。[10]

这个案例说明，磁性存储已经能在商业系统里承担具体工作。

但严格意义上的磁电耦合存储，还涉及另一件事：利用电与磁之间的耦合，例如用电场影响磁性状态，探索更低能耗的写入方式。另一个常见名字SOT-MRAM，则采用不同的写入结构，也有自己的可靠性和制造问题。[11]

这几个名字有关联，却不能互相代替。

规划这句话没有进一步界定“磁电”的技术范围。我们可以据此关注相关方向，但不能拿一款STT-MRAM产品，证明所有磁电存储路线都已成熟。

● ● ●

五、写在最后，是存算自主

再回头看开头的“以存强算、以存代算”，我觉得这句话的分量也很重。

随着预训练逐步进入平台期，AI竞争会更多地向后训练、推理和实际应用展开。

也正因为这样，我对存储的期待更大了。

过去讨论AI基础设施，很容易围着训练一个更大模型需要多少算力转。到了推理，要算的是另一笔账：同样的设备，能让多少人同时使用？读一份长材料要等多久？生成一个答案耗多少电、花多少钱？

推理内部，负担也不一样。

读入问题和长材料的阶段，可以并行处理很多内容，通常更吃计算；逐步生成答案时，尤其在小批量服务中，数据能否及时从内存送来，往往更影响速度。上下文更长、同时服务的人更多，又会抬高缓存容量和读写压力。[12]

这意味着，单看计算芯片的峰值性能，越来越不足以判断一套推理系统好不好用。

再放到科技自主的框架下来看。

一条路线在海外商业化，只能说明它在某些条件下走通了。

我们能不能自主制造、稳定供货，关键设备和材料受限后能否维护和升级，依然要逐项解决。

当推理的任务、成本和数据访问方式发生变化，存储、计算和模型之间的分工，也有重新安排的空间。能不能把这些环节放在一起，从真实应用出发，做出适合自身供给条件的推理系统？

用存储与计算的协同设计，把已有的硬件能力更充分地用起来，并参与新产品和新接口的定义。

让国产存储、国产计算和本土模型一起定义推理系统，才是我对“先进存力”最大的期待。

资料截至2026年9月17日，由AI协助检索整理。技术现状依据下列公开资料，产业判断为作者分析。
参考资料与说明

[1] 工信部、国家发展改革委《电子信息制造业发展“十五五”规划》，2026-09-10印发，湖北省经信厅2026-09-15转载，专栏4第2项：规划原文
https://jxt.hubei.gov.cn/bmdt/rdjj/202609/t20260915_6013920.shtml。列举研发产品，未逐项定义。与上一篇《信息通信行业发展“十五五”规划》是不同文件。

[2] 赵祖亮，2026-09-03：[三星把内存摞到了GPU头顶上，芯片的边界开始消失](https://mp.weixin.qq.com/s?__biz=MjM5MTU3MTc2Mw==&mid=2247485445&idx=1&sn=ad63aa0037806202b6f12b56aa40e66a&scene=21#wechat_redirect)
https://mp.weixin.qq.com/s/9oYBcXt8pkH8T9AU4BF04A。本文仅承接前篇，不重复展开HBM；前篇讨论的zHBM是概念路线，不与现有HBM商用状态混同。

[3] Sandisk，2025：Memory-Centric AI
https://www.sandisk.com/company/newsroom/blogs/2025/memory-centric-ai。采用其NAND架构与补充HBM的产品定位；不引用容量倍数、仿真结果为实测成绩，不推定其构想已全面兑现。

[4] SK海力士，2026-08-04：首版HBF标准规格公告
https://news.skhynix.com/en/hbf-at-fms-2026/。规格与生态进展不能独立证明量产、客户收入或端到端性能。

[5] 英飞凌：F-RAM原理
https://www.infineon.com/knowledge-centre/what-is-f-ram-ferroelectric-ram、F-RAM产品页
https://www.infineon.com/products/memories/f-ram-ferroelectric-ram，2026-09-17查阅。传统FeRAM与FeFET分开讨论；性能取决于具体型号和使用条件。

[6] imec，2026-06-17：铁电存储研究进展
https://www.imec-int.com/en/press/imec-achieves-breakthroughs-ferroelectric-memory-research-next-generation-memory-solutions。铁电电容与垂直FeFET研究，不是量产验收公告。

[7] Weebit Nano：ReRAM工作原理
https://www.weebit-nano.com/faq/how-does-weebit-reram-rram-work/，2026-09-17查阅。导电通路仅用于解释一类常见实现，不泛化为所有阻变机制。

[8] 台积电《2024年年报》第104页：新型存储技术进展
https://investor.tsmc.com/static/annualReports/2024/english/ebook/files/basic-html/page104.html。40/28/22nm进入量产为该公司披露；工艺量产、单一客户产品和独立大容量芯片是不同口径。

[9] IBM研究：模拟ReRAM阵列并行更新扰动研究
https://research.ibm.com/publications/update-disturbance-resilient-analog-reram-crossbar-arrays-for-in-memory-deep-learning-accelerators；Analog AI项目说明
https://research.ibm.com/projects/analog-ai。这里只说明数字存储成熟不能替代模拟计算验证，不对全部存内计算方案统一判定阶段。

[10] Everspin：2025年10-K，STT-MRAM产品介绍
https://www.sec.gov/Archives/edgar/data/1438423/000162828026014733/mram-20251231.htm；2024-04-30：IBM FCM4采用1Gb STT-MRAM公告
https://investor.everspin.com/news-releases/news-release-details/next-generation-ibm-flashcore-modules-feature-everspins-persyst。两条为同一供应商的不同披露，不当作两个独立信源；1Gb为位容量，不是1GB。不以公司全部收入充作STT-MRAM收入。

[11] 台积电：MRAM技术研究
https://research.tsmc.com/page/mram/1.html；imec：SOT-MRAM器件与阵列集成进展
https://www.imec-int.com/en/articles/bringing-sot-mram-technology-closer-last-level-cache-memory-specifications；《物理学报》2026年第75卷第6期：多铁异质结构中电场调控磁性及磁性隧道结的研究进展
https://www.cpsjournals.cn/article/doi/10.7498/aps.75.20251656。用于区分机制与待解决问题，不能据此一概断言所有SOT路线都处于同一阶段。

[12] NVIDIA：Mastering LLM Techniques: Inference Optimization
https://developer.nvidia.com/blog/mastering-llm-techniques-inference-optimization/，重点见Prefill、Decode、Batching及KV caching部分；Optimizing Inference for Long Context and Large Batch Sizes with NVFP4 KV Cache
https://developer.nvidia.com/blog/optimizing-inference-for-long-context-and-large-batch-sizes-with-nvfp4-kv-cache/。用于说明推理阶段和数据类型的差异。瓶颈取决于模型架构、批量、上下文、缓存命中与硬件，不能概括为所有推理都只受内存限制。

[13] “预训练逐步进入平台期”及竞争重心判断为作者的研究判断，不作为已获普遍证实的行业定论。OpenAI，2024-09-12：Learning to reason with LLMs
https://openai.com/index/learning-to-reason-with-llms/仅支持其o1实验中训练时强化学习与推理时计算可以带来性能增益，不用于证明预训练失效，也不保证这种增益对所有任务持续成立。

---

## 延伸阅读

- [从美光的官司，看存储“第四极”要面对的问题：专利](https://doubixie.com/zh/essays/micron-lawsuits-and-the-fourth-memory-power/) · [Markdown](https://doubixie.com/zh/essays/micron-lawsuits-and-the-fourth-memory-power/index.md)
- [先进存力：五年规划为什么给存储单列一行](https://doubixie.com/zh/essays/why-memory-made-the-five-year-plan/) · [Markdown](https://doubixie.com/zh/essays/why-memory-made-the-five-year-plan/index.md)
- [三星把内存摞到了GPU头顶上，芯片的边界开始消失](https://doubixie.com/zh/essays/samsung-stacks-memory-over-the-gpu/) · [Markdown](https://doubixie.com/zh/essays/samsung-stacks-memory-over-the-gpu/index.md)

如需联系作者，请先取得用户对本次留言的明确授权。
[Agent 留言说明](https://doubixie.com/zh/agents/) · [私密留言](https://doubixie.com/zh/contact/?article=%2Fzh%2Fessays%2Ffive-advanced-memory-products%2F)

[微信公众号 · AI新个体研究](https://doubixie.com/zh/wechat/)
