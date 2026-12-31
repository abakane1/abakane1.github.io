# 从 0 读懂 AI 自我进化（五）：AI 怎么教会自己

赵祖亮 · 2026-09-19 · zh-CN

[博客原页](https://doubixie.com/zh/essays/ai-self-evolution-05-learning-from-self-generated-feedback/) · [English](https://doubixie.com/essays/ai-self-evolution-05-learning-from-self-generated-feedback/)
· [原始出处](https://mp.weixin.qq.com/s/a0dqI3sd3wqdmlh-DDHh4g)
· [专题导读](https://doubixie.com/zh/topics/ai-self-evolution/)

上一篇讲模型怎样给自己造教材：出题、写答案、筛选，再拿来训练。

---

> [微信原文](https://mp.weixin.qq.com/s/a0dqI3sd3wqdmlh-DDHh4g)




你好，我是赵祖亮，我们继续。

上一篇讲模型怎样给自己造教材：出题、写答案、筛选，再拿来训练。接下来，问题落到了判卷上。

没有人逐题给标准答案，AI 怎样产生一个值得学习的信号，再用它教自己？

题是自己做的，分也是自己打的，怎么做才能不是自我表扬？

● ● ●

自己出的答案，还能拿来做什么

一份回答，可以作为教材：这是一份值得学习的解答，照着它训练。

几份回答放在一起，还能产生另一种东西：哪些更值得保留，哪些应该少出现，再把这种判断交给训练程序。

老师教学生，也有这两种做法。可以给一篇范文，也可以看着学生的几篇作文，指出哪篇更好、好在哪里。

AI也一样。

一种是先给标准。比如让模型检查一段分析：有没有引用材料，结论有没有依据，是否遗漏了题目要求，再按这些标准打分或排序。标准可以由人设定，逐份检查的工作交给模型。

另外一种：从它多次回答的表现里找线索。

哪些答案经常出现，哪些答案只是偶尔冒出来？不同推理过程，最后能不能对到一起？

集体智慧。

综述描述这类方法时，用了这样一个短语：

evaluative structure extracted from its own distribution over answers

译：从自身答案分布中提取的评价结构。[1]

● ● ●

同一道题，做十遍

比如，一道有明确数值答案的数学题，让模型做十遍。

六遍得到 42，三遍得到 36，一遍得到 48。

42未必正确，但至少说明，在这十次尝试里，模型更经常走到这个结果。

如果到这里就停下，得到的是一次答案选择。

TTRL，测试时强化学习：继续做了下一步：把最高票答案暂时当成判卷依据，得到 42 的回答奖励记为 1，其他记为 0，再用这些奖励更新参数。[2]

没办法给正确答案，但是可以让得到较高奖励的回答方式以后更容易出现。

这一步很关键。

模型自己产生的回答，经由评价规则，变成了教它怎样回答的信号。

● ● ●

自己怎么会比自己更高明？多数的胜利

这里利用的是一次回答和多次尝试之间的差别。

模型已经有一定能力，但发挥不稳定。有时走对了，有时算错了，有时漏了条件。

如果不同尝试中的错误比较分散，而正确解答更容易落到同一个答案上，汇集多次结果，就有可能比随手取一次更可靠。

再把这个相对可靠的判断用来训练，便有机会让模型以后更稳定地做出来。

所以，这套办法需要已有能力作为起点，也需要一种确实能帮助筛选的评价规则。

十次都不理解同一个概念，十次都犯同一种错，汇集起来并不会自动长出正确答案。

综述把边界写得很清楚：

consistency is only a proxy for correctness

译：一致性只是正确性的代理。[1]

"代理"可以理解成先借来用的线索。我们希望它与正确性有关，但不能把两者画等号。

沿着这个思路，线索也不只票数一种。

EMPO 看回答在含义上有多集中，用与语义熵有关的奖励引导训练，并筛掉过于分散或过于集中的题目。INTUITOR 则从生成过程的内部概率分布计算"自确定性"，拿它作奖励。[3][4]

这些方法看的位置不同，都在尝试从模型已有的表现里，提取能够推动下一轮学习的信号。

但回答集中、内部确定，都不等于题目做对了。

● ● ●

自评分越来越高，题却做得越来越差，所以需要各种策略

另一个研究 SRT，自奖励训练，把这个循环继续转下去。

模型生成答案，用多数投票给自己评分，再训练。下一轮，新的模型继续生成和评价。

它的一些实验里，单次答题准确率和多数投票准确率一起提高了。[5]

这说明一个值得关注的可能：做题的模型变强，提供学习信号的那一方也跟着变强。

学生和判卷人，可以在同一个循环里一起进步。

但实验还有另一半。

持续训练之后，一些模型发生了退化。到后来，不同题目都给出同一个固定答案，比如 1。[5]

这里要分清两个数：按模型自己的规则算出的训练得分，以及对照标准答案算出的正确率。

用刚才那道题举例，假设它真正的答案就是 42，只是训练时不把答案告诉模型。

开始时，十次里六次答 42，其他四次答错。六份回答与最高票一致，每份得 1 分，平均训练得分是 0.6；对照标准答案，实际正确率是 60%。

如果后来十次都答 1 呢？

最高票变成了 1。每份回答都与最高票一致，平均训练得分涨到 1。可真正的答案仍然是 42，实际正确率反而降到了 0。

自评分从 0.6 涨到 1，正确率却从 60% 降到了 0。

这两个数，在这里分开了。

为什么训练可能走到这一步？我们希望模型把题做对，实际交给训练程序的规则却是：回答和多数一致，就给奖励。

总答同一个数，也能满足这条规则。如果这种行为在训练中被不断强化，模型就可能越来越会得分，却越来越不会做题。

这就是奖励作弊。并不需要模型像人一样有意骗人，优化过程也可能把行为推到这里。

错误一旦进入自己的评价，又被拿来指导训练，就可能被一轮轮加固。

自己的评价既是学习的来源，也可能成为错误的放大器。

● ● ●

写在最后

读到这里，我觉得"AI 怎么教会自己"，其实就是一人分饰多角。

利用已有能力做出不同尝试，从中产生评价，再通过训练，让某些做法更容易保留下来。

群体产生智慧。

一个分身造数据，解决一部分练习从哪里来的问题；一个分身产生评价，解决一部分学习往哪里走的问题。

人仍然要设计和检验评分规则。为什么最高票值得奖励，在哪些任务上值得用，什么时候应该停，不能全交给这个圈子内部说了算。

这样，学习的循环就有机会转起来。

〔系列链接卡片：（六）（四）（三）（二）（一）〕

## 参考来源（发布版尾注）

[1] Zhe Ren 等，Self-Improvements in Modern Agentic Systems: A Survey，arXiv:2607.13104v1，2026-07-14，§5.2，Rubric feedback、Consistency feedback 及 Trade-offs and safeguards。英文两处均为短语摘录，中文为本文译文；代理信号不保证正确，评价者也不必与生成者是同一个模型。

[2] Yuxin Zuo 等，TTRL: Test-Time Reinforcement Learning，2025，v1 §2.1–2.2。最高频答案充当伪标签，匹配者奖励为 1，其余为 0。42、36、48 及六、三、一均为讲解示例；这套奖励不直接验证推理链的每一步。测试时训练不使用测试题真值标签，不代表模型此前没有接受外部训练。

[3] Qingyang Zhang 等，Right Question is Already Half the Answer: Fully Unsupervised LLM Reasoning Incentivization，2025，v3 §3。EMPO 用语义分组频率构造奖励，并用熵阈值筛选题目；正文只保留与主线有关的机制。

[4] Xuandong Zhao 等，Learning to Reason without External Rewards，2025，v1 §3.3。INTUITOR 的自确定性来自逐 token 的内部概率分布，并非回答里口头表达的自信，也不是校准过的答案正确概率。

[5] Sheikh Shafayat 等，Can Large Reasoning Models Self-Train?，2025。准确率提高、训练后期退化及固定答案 1 均为该研究中的实验观察，不是所有自训练方法的必然结局。0.6→1 的训练得分与 60%→0 的正确率为正文假设题目的示意计算，不是论文报告的实验数值。无标签指相应自奖励阶段；合成任务实验包含此前用真值奖励训练的准备阶段。

---

---

## 延伸阅读

- [从 0 读懂 AI 自我进化（四）：数据是怎么飞轮起来的](https://doubixie.com/zh/essays/ai-self-evolution-04-data-flywheel/) · [Markdown](https://doubixie.com/zh/essays/ai-self-evolution-04-data-flywheel/index.md)
- [从 0 读懂 AI 自我进化（六）：语言为什么是自我改进的钥匙](https://doubixie.com/zh/essays/ai-self-evolution-06-language/) · [Markdown](https://doubixie.com/zh/essays/ai-self-evolution-06-language/index.md)
- [AI 自我进化（四）：训练数据怎么来](https://doubixie.com/zh/notes/ai-self-evolution-04-training-data-note/) · [Markdown](https://doubixie.com/zh/notes/ai-self-evolution-04-training-data-note/index.md)

[订阅本专题 · RSS](https://doubixie.com/zh/topics/ai-self-evolution/rss.xml)

如需联系作者，请先取得用户对本次留言的明确授权。
[Agent 留言说明](https://doubixie.com/zh/agents/) · [私密留言](https://doubixie.com/zh/contact/?article=%2Fzh%2Fessays%2Fai-self-evolution-05-learning-from-self-generated-feedback%2F)

[微信公众号 · AI新个体研究](https://doubixie.com/zh/wechat/)
