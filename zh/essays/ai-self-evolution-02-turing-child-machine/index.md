# 从 0 读懂 AI 自我进化（二）：图灵为什么要造一台“儿童机”（Child Machine）

赵祖亮 · 2026-08-31 · zh-CN

[博客原页](https://doubixie.com/zh/essays/ai-self-evolution-02-turing-child-machine/) · [English](https://doubixie.com/essays/ai-self-evolution-02-turing-child-machine/)
· [原始出处](https://mp.weixin.qq.com/s/gvxBGn9JGfN1FrAt3tkPfQ)
· [专题导读](https://doubixie.com/zh/topics/ai-self-evolution/)

“儿童机”是图灵原文里的 Child Machine，不是给儿童使用的机器。它指的是一台模拟儿童初始心智、可以通过教育逐渐成长的机器。

---

> [微信原文](https://mp.weixin.qq.com/s/gvxBGn9JGfN1FrAt3tkPfQ)


周六下午有点时间，继续。

读到图灵的“儿童机”，我稍微停了一下。

先解释标题。

“儿童机”是图灵原文里的 Child Machine，不是给儿童使用的机器。它指的是一台模拟儿童初始心智、可以通过教育逐渐成长的机器。

把图灵 1950 年的原文找了出来，让 AI 给我解释了一下，才发现不止如此。他已经把今天机器学习的几个基本问题放在了一起：初始结构是什么，怎样教育，经验怎样进入机器，奖励和惩罚怎样改变行为，以及为什么光靠奖惩还不够。

问题也随之冒了出来。

既然图纸这么早就有了，为什么现代机器学习还要等七十多年？今天主要还是弄了明白这个事情。

开始之前，还有一个概念，到什比的 Homeostat：机器受到扰动后，会调整内部状态，直到重新稳定，它已经会改自己，但改的目的还是回到原来的范围，这个其实是学习的雏形，是为了保持设定的初始，也就是稳定。

![W. Ross Ashby 于 1948 年制造的 Homeostat](https://doubixie.com/essays/ai-self-evolution-02-turing-child-machine/figure-01.jpg)

阿什比的 Homeostat，由四个相互连接的单元组成。图片：Mick Ashby / Wikimedia Commons，CC BY-SA 4.0。

我的理解是：稳态守底线，自我改进抬上限。

图灵想设计的是，正是能力怎样从教育和经验里长出来。

● ● ●

图灵到底想造什么？

![1951 年的艾伦·图灵](https://doubixie.com/essays/ai-self-evolution-02-turing-child-machine/figure-02.jpg)

1951 年的艾伦·图灵。图片：Elliott & Fry / Wikimedia Commons，公共领域。

图灵是个神人，网上有很多解读，可以去看看

他设计这台机器的出发点很简单。

与其试图写一个程序，直接模拟成年人的心智，为什么不先模拟儿童的心智，再对它进行教育？

在他的比喻里，儿童的大脑像一本刚从文具店买来的笔记本：机制不多，空白页很多。

真正复杂的部分，不必全部预先写进程序，可以在后面的教育和经验里慢慢形成。

他因此把问题分成两部分：

一部分是“儿童程序”，另一部分是教育过程。

图灵并不认为第一台儿童机就会好用。他说，要先教一台，看看它学得怎么样；再换一台，比较哪里更好、哪里更差。儿童机的结构像遗传材料，对机器的修改像变异，实验者的判断则像自然选择。

有点遗传算法的味道。

但实验者不必真的像自然演化那样盲目。如果能找到机器的弱点，就可以有方向地提出修改。

读到这里，我忽然觉得，“儿童机”不是一台具体的机器，更像一种造智能的办法。

人不再把所有规则一条条写进去，而是先造一个可以改变的初始结构，再给它经验，让能力从里面长出来。

● ● ●

奖惩和语言

更有意思的是，图灵不只说“机器可以学习”，还继续追问：到底怎么教？

他给出的一个办法是奖励和惩罚。

惩罚信号出现以前发生的动作，以后少重复；带来奖励的动作，以后多重复。图灵还特意说明，这种定义并不要求机器真的感到痛苦或者快乐。

今天再看，这已经很像强化学习最朴素的轮廓。

但图灵很快又发现，只有奖惩不够。

如果老师没有别的沟通方式，能传给学生的信息，就不会超过奖励和惩罚的次数。想靠一次次“对”与“错”，让机器自己猜出一整段知识，代价太高了。

所以还需要另一条通道：语言。

老师可以通过符号语言直接告诉机器做什么，再用奖惩调整它是否学对。语言把大量信息一次送进去，奖惩则负责校正方向。

这刚好接上上一篇的问题。

自然语言开始把修改从难以理解的低层空间，搬到可以表达和操作的语义层。现在回头看，图灵在 1950 年已经碰到了同一个瓶颈：纯粹依靠试错，信息带宽太低；有了语言，教育才可能加快。

● ● ●

为什么还要等七十多年？

图纸并不等于工程。

首先，机器要有一个真正可以从经验中学习的内部结构。

1986 年，Rumelhart、Hinton 和 Williams 发表反向传播论文，展示了多层网络如何根据输出误差反复调整连接权重，让隐藏层逐渐形成对任务有用的内部表示。

至少，训练多层网络这件事向前走了一大步，可数据和算力还没有同时跟上。

2012 年，AlexNet 使用 130 万张图像训练深层卷积网络，并用 GPU 大幅加快计算。数据、训练方法和算力，终于在同一个结果里碰到了一起。

![AlexNet 网络结构示意图](https://doubixie.com/essays/ai-self-evolution-02-turing-child-machine/figure-03.png)

AlexNet 网络结构示意图。图片：Daniel Voigt Godoy / Wikimedia Commons，CC BY 4.0。

所以，不能简单地说，那几十年的人没有看懂图灵。

在当时的计算条件下，直接写规则、做逻辑推理的符号系统更容易跑起来，结果也更容易检查。自我改进的想象，也随之转向可以被明确读写和修改的知识、规则与程序。

历史不是拿着今天的答案做选择题。

图灵画下的是方向。真正走过去，还要等算法、数据、算力，以及一整套训练方法陆续出现。

● ● ●

从这个角度看，有点“一张蓝图绘到底”的感觉

站远一点看，今天训练大模型的过程，很像儿童机的工业化版本。

预训练让它先读大量材料，监督微调教它怎样完成具体任务，偏好反馈再告诉它什么样的回答更好。

图灵设想的初始结构、教育、经验、语言和奖惩，至少在工程表面上，都能找到对应物。

但这里还有一个边界。

模型结构由人设计，训练数据由人准备，损失函数和奖励由人设定，课程学什么、先学什么，也主要由人决定。

到这里，开始把问题再往上推一层：如果学习可以改参数，那么，能不能连“怎样学习”也一起修改？

现代Agent 的理念开始出现了。

今天一些 Agent 已经开始做这件事的外层版本：自己生成任务，自己检查结果，根据失败修改提示词、记忆、工具和工作流程。

这当然还不等于机器已经能够完整地改进自己。

但被修改的对象，又往上走了一层。

● ● ●

写在最后

读到这里，我脑子里冒出一句有点绕的话：

未来之所以是未来，是因为未来。

事后回头看，我们很容易列出那张清单：

当年缺算法，缺数据，缺算力。

好像只要把三样东西等齐，历史自然就会发生。

可站在 1950 年，没有人知道缺的东西什么时候来，以什么样子来，又会不会从另一条路来。

图灵在那篇论文最后写道：

我们只能看清前方不远处，但那里有大量的事等着做。

七十多年以后，这句话还是有意思。

工程和研究，确实是两条完全不同的路。

参考来源

: Zhe Ren 等：《Self-Improvements in Modern Agentic Systems: A Survey》，arXiv，2026-07-14。arXiv 原文

: Alan M. Turing：《Computing Machinery and Intelligence》，Mind，1950。Oxford Academic 原文

: David E. Rumelhart、Geoffrey E. Hinton、Ronald J. Williams：《Learning representations by back-propagating errors》，Nature，1986。Nature 原文

: Alex Krizhevsky、Ilya Sutskever、Geoffrey E. Hinton：《ImageNet Classification with Deep Convolutional Neural Networks》，NIPS，2012。NIPS 论文页

---

## 延伸阅读

- [从 0 读懂 AI 自我进化（三）：我终于看懂了现代 Agent，RSI 是顺着这张图纸自然出现的下一步](https://doubixie.com/zh/essays/ai-self-evolution-03-modern-agent-to-rsi/) · [Markdown](https://doubixie.com/zh/essays/ai-self-evolution-03-modern-agent-to-rsi/index.md)
- [从 0 读懂 AI 自我进化（一）：从高斯找一颗星星讲起](https://doubixie.com/zh/essays/ai-self-evolution-01-gauss-ceres/) · [Markdown](https://doubixie.com/zh/essays/ai-self-evolution-01-gauss-ceres/index.md)
- [AI 自我进化（四）：训练数据怎么来](https://doubixie.com/zh/notes/ai-self-evolution-04-training-data-note/) · [Markdown](https://doubixie.com/zh/notes/ai-self-evolution-04-training-data-note/index.md)

[订阅本专题 · RSS](https://doubixie.com/zh/topics/ai-self-evolution/rss.xml)

如需联系作者，请先取得用户对本次留言的明确授权。
[Agent 留言说明](https://doubixie.com/zh/agents/) · [私密留言](https://doubixie.com/zh/contact/?article=%2Fzh%2Fessays%2Fai-self-evolution-02-turing-child-machine%2F)

[微信公众号 · AI新个体研究](https://doubixie.com/zh/wechat/)
