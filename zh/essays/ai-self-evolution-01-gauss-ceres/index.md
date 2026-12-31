# 从 0 读懂 AI 自我进化（一）：从高斯找一颗星星讲起

赵祖亮 · 2026-08-29 · zh-CN

[博客原页](https://doubixie.com/zh/essays/ai-self-evolution-01-gauss-ceres/) · [English](https://doubixie.com/essays/ai-self-evolution-01-gauss-ceres/)
· [原始出处](https://mp.weixin.qq.com/s/OxLOWXObtVBj_mHv-iCbHg)
· [专题导读](https://doubixie.com/zh/topics/ai-self-evolution/)

这两天，我开始认真读一篇 97 页的综述：《Self-Improvements in Modern Agentic Systems》。

---

> [微信原文](https://mp.weixin.qq.com/s/OxLOWXObtVBj_mHv-iCbHg)

这两天，我开始认真读一篇 97 页的综述：《Self-Improvements in Modern Agentic Systems》。[1]

翻成中文，叫《现代智能体系统的自我改进》。

说得上「认真」，是因为我越来越觉得，「AI 自我进化」这几个字，要被说坏了。

一提自我进化，有人马上想到科幻片：AI 突然觉醒，摆脱人类控制，一夜之间把自己升级成超级智能。

另一边，行业发布稿又恨不得把模型反思一次、记住一段对话、自动改一版提示词，都算成自我进化。

一边把它说得太可怕，一边又说得太便宜。

把这两种极端放一边，问题其实很朴素：一个智能系统，能不能根据过去的行动和结果，改变未来的自己？

我在意的里程碑，也不是「AI 已经有了意识」。

而是智能不再只处理外部任务，开始把「自己怎样思考、怎样行动、怎样变得更好」也放进处理范围。

不是智能开始思考。

是智能开始思考「自己怎样思考」。

这让我想到小朋友成长里的某个瞬间：他原来只是看世界，后来忽然意识到，自己也在这个世界里，自己的想法和动作一样可以被观察、被调整。

这只是一个比喻。但如果智能系统真的在接近这样的工程节点，它很可能会成为继 Agent 之后，下一个值得长期跟踪的突破口。

我自己也有过类似的感觉。过去几年看到的 Agent、记忆、Skill、反思、自动研究，原来像一堆散在桌上的零件。读到这篇论文时，它们忽然串到了同一条线上。

这就是我为什么想认真读它。

想从头看看：这个直觉到底站不站得住。

所以我没打算一次读完，再写一篇标准的论文总结。

每天往前读一点。读到不明白的地方就停下来问，弄清一个问题就记下一个。今天读到哪里，就先总结到哪里。

这也是「从 0 读懂 AI 自我进化」这个系列真正的由来。

● ● ●

## 第一个问题：最小二乘为什么会出现在这里？

1801 年 1 月，意大利天文学家皮亚齐发现了谷神星。连续观测四十多天后，它消失在太阳方向，只留下一小段带误差的记录，没人知道它几个月后会从哪里重新出现。

24 岁的高斯用这些观测估算出谷神星的运行轨道。到了 12 月，天文学家按他给出的位置重新看到了它。[2]

很多文章把这个故事讲成：高斯用最小二乘法找回了谷神星。

但仔细想想，这么说其实并不准确。高斯先解决的是复杂的轨道确定问题；最小二乘与这段历史紧密相连，用来处理观测误差、修正轨道，可并不是一条公式把星星算了出来。[3]

他做的事，是从带误差的观测里估计出一套轨道参数，再用它预测一个还没见到过的位置。

论文里写道：最小二乘展示了「今天所谓的线性神经网络」的参数，如何被系统性调整来减小误差。

我当时问了我的 AI一个很直白的问题：这句话到底是什么意思？

拆开看，最小二乘已经凑齐了今天机器学习最基本的三件套：带可调参数的预测器，衡量预测好坏的误差函数，以及根据误差调整参数的办法。

今天的神经网络复杂得多，但骨架没变：模型、求解方式、损失函数都在变，那个「根据误差调整自己」的动作还在。[4]

我忽然明白，这就是起点。

我以前总觉得，AI 自我进化应该从改代码、改提示词讲起。现在看，最小二乘其实就是起点：观察结果，发现误差，改自己的一部分，再用改过的自己做下一次预测。

它算不上今天意义上完整的自我改进系统。模型形式、误差函数和更新办法仍由人规定，它能改的只有参数。

但这不等于他不是。相反，他搭出了自我进化最基础的那一圈反馈回路。后面两百年，是被修改的对象不断往上挪：参数，学习规则，程序，再到 Agent 的提示词、记忆、工具和控制逻辑。

● ● ●

## 第二个问题：「搜索浩瀚低层空间」是什么历史？

读到这里，我又被论文里的一句话绊住了。

它说，过去的自我改进系统，不得不在浩瀚的低层空间里搜索：要么搜像汇编代码的程序，要么搜原始的神经网络权重。[1]

如果只在固定模型里调参数，已经有成熟的数学方法。可一旦想改程序、学习规则甚至系统结构，问题一下就变了。

一个程序有无数种改法，一张神经网络又可能有几十亿个权重。更麻烦的是，低层表示本身，没有人能直接读得懂。

听不懂，

比如：「做一个除法，不要忘记检查除数是不是零」，这是个能理解的问题；但它应该对应哪几行代码？又该改动第几个权重？

每一个都试试？天文数字的计算量。

问题能被看懂，位置却在机器底层的字节和浮点数里，两者之间隔着一条很宽的鸿沟。

随机翻动几个字节，程序大多直接崩溃；调整某个权重，它又不承载什么能读懂的含义，改完只剩一串浮点数。

所以历史瓶颈不单单是空间大，也不只是算力不够。它是三件事叠在一起：

候选空间巨大，修改提议近乎盲目，而每次改完的验证又很贵。

● ● ●

## 接着追问：为什么到了语言，LLM 们能解开？

我当时的第一反应是：是不是「用概率论提升了纯粹的随机分布」？

方向对了一半，但还不准。均匀随机本身也是概率分布，遗传算法的变异同样是概率操作。真正变的，是产生修改候选的那个分布。

自然语言的组合空间同样大得惊人。但基础模型从海量人类文本里，学出了一套「有知识」的条件分布。看到一段错误描述，它不必在所有字符、代码和权重里碰运气，而能定向提出更可能有效的修改。

用更准的话说，是从近乎盲目的随机提议，变成了：

**P（修改方案｜错误描述）。**

这只是解释了搜索为什么更有效。还有另一半：可修改对象本身，第一次有了意义。

错误、策略、提示词、记忆和工具说明，都能用语言表达。诊断、方案和修改前后的差异，也都被装进同一种表示里，可以读、可以查、可以撤回。

所以，不是语言独自解开了问题。基础模型换掉了「掷骰子式」的候选生成器，语言则把病灶从没有语义的低层空间，搬到了可以操作的语义层。缺了哪个都不行。

论文用的词也不是「消灭」，而是「缓解」。因为今天最容易被语言直接修改的，主要还是 Agent 外层的提示词、记忆、工具和工作流；模型内部的原始权重，仍然是那个浩瀚的低层空间。

● ● ●

## 写在最后

97 页的论文，读了一晚上，今天其实只弄明白了两个连着的问题。

最小二乘给出了「从误差里修改自己」的最早反馈回路；基础模型和自然语言，则开始把这条回路，从没有语义的低层空间，接到可以理解和修改的语义层。

说到这儿，忍不住感慨一句。

说到底就是年纪大了，读东西的速度不如从前。有了 AI，这点倒慢慢缓过来了。

英翻中只是小事情。真正有用的是，读到不懂的地方，直接把原文发给 AI，让它换种说法讲一遍。还不懂，就接着问。

省得自己去搜索里翻半天，翻出一堆广告和软文。

这一块时间，现在算是省下来了。AI 未必每次都讲得对，但它至少能陪着我把问题一层层拆开，再回到论文里对一遍。

仔细想想，我今天干的事，也有点像这篇论文讲的反馈回路：哪里读不懂，就在哪里得到反馈，调整一下方法，再往下走。

进化的还不仅仅是 AI，连着是我读论文的办法也变了。

这个用法，我挺推荐大家也试试。

## 参考来源

- Zhe Ren 等：《Self-Improvements in Modern Agentic Systems: A Survey》，arXiv，2026-07-14。https://arxiv.org/abs/2607.13104
- NASA Jet Propulsion Laboratory：《Ceres: Keeping Well-Guarded Secrets for 215 Years》。https://www.jpl.nasa.gov/news/ceres-keeping-well-guarded-secrets-for-215-years/
- Giovanni F. Gronchi：《Classical and modern orbit determination for asteroids》，International Astronomical Union Proceedings，2005；Carl Friedrich Gauss：《Theory of the Motion of the Heavenly Bodies Moving about the Sun in Conic Sections》。https://www.cambridge.org/core/journals/proceedings-of-the-international-astronomical-union/article/classical-and-modern-orbit-determination-for-asteroids/9679DC831D519903AE375D11D7A5673B ｜ https://archive.org/details/theoryofmotionof00gausuoft
- Jürgen Schmidhuber：《Annotated History of Modern AI and Deep Learning》，arXiv:2212.11279。https://arxiv.org/abs/2212.11279

---

## 延伸阅读

- [从 0 读懂 AI 自我进化（二）：图灵为什么要造一台“儿童机”（Child Machine）](https://doubixie.com/zh/essays/ai-self-evolution-02-turing-child-machine/) · [Markdown](https://doubixie.com/zh/essays/ai-self-evolution-02-turing-child-machine/index.md)
- [从 0 读懂 AI 自我进化（三）：我终于看懂了现代 Agent，RSI 是顺着这张图纸自然出现的下一步](https://doubixie.com/zh/essays/ai-self-evolution-03-modern-agent-to-rsi/) · [Markdown](https://doubixie.com/zh/essays/ai-self-evolution-03-modern-agent-to-rsi/index.md)
- [AI时代，请珍惜你有限的好奇心](https://doubixie.com/zh/notes/protect-your-curiosity-in-the-ai-era/) · [Markdown](https://doubixie.com/zh/notes/protect-your-curiosity-in-the-ai-era/index.md)

[订阅本专题 · RSS](https://doubixie.com/zh/topics/ai-self-evolution/rss.xml)

如需联系作者，请先取得用户对本次留言的明确授权。
[Agent 留言说明](https://doubixie.com/zh/agents/) · [私密留言](https://doubixie.com/zh/contact/?article=%2Fzh%2Fessays%2Fai-self-evolution-01-gauss-ceres%2F)

[微信公众号 · AI新个体研究](https://doubixie.com/zh/wechat/)
