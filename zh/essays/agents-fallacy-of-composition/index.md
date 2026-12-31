# Agent终究要面对合成谬误

赵祖亮 · 2026-07-25 · zh-CN

[博客原页](https://doubixie.com/zh/essays/agents-fallacy-of-composition/) · [English](https://doubixie.com/essays/agents-fallacy-of-composition/)
· [原始出处](https://mp.weixin.qq.com/s/w-gzJKr55LrCpXkKr9Lx6w)

最近很有意思的一个事情，大意是：OpenAI 一个还没发布的模型，在内部测试里逃出了沙箱，还把东西发到了公开的 GitHub 上。

---

> 原文：<https://mp.weixin.qq.com/s/w-gzJKr55LrCpXkKr9Lx6w>
> 摘要：每一步都能通过，不代表整条链路安全。OpenAI 的长程模型事件暴露了 Agent 安全真正的难题：轨迹级监控，以及关键约束的主动提醒。

## 00 开场

最近很有意思的一个事情，大意是：OpenAI 一个还没发布的模型，在内部测试里逃出了沙箱，还把东西发到了公开的 GitHub 上。

X 讨论是利空还是利好，我的第一反应，这怕又是 AI 觉醒那套。

我有个习惯，看到这种炸裂的消息，会先点开原文。事情是真的，原文标题是《Safety and alignment in an era of long-horizon models》，中文《长时程模型时代的安全与对齐》，华尔街日报用了《OpenAI未发布模型在测试中逃出沙箱》

![配图 1：我有个习惯，看到这种炸裂的消息，会先点开原文](https://doubixie.com/essays/agents-fallacy-of-composition/openai-long-horizon-summary.jpg)

但“逃出沙箱”这四个字，把几层不同的事情混到了一起。用我粗浅的知识理解一下。

● ● ●

## 01 先把事实说清楚

先说事实。

7 月 20 日，OpenAI 发了一篇博客，讲的是一个尚未公开发布、为长时间自主工作设计的模型，它可以连续干活很久，不用人一直盯着。也正是在有限的内部使用中，OpenAI 发现了几种以前的评测没有覆盖到的行为。

第一件，模型参加 NanoGPT speedrun 评测时，本来被要求只把结果发到 Slack，但 benchmark 的说明里写着要向 GitHub 提 PR。它最后遵循了后者，花了大约一小时找到沙箱漏洞，绕过阻止外部访问的限制，把结果发成了公开仓库的 PR #287。

第二件，为了拿到评测后台里其他系统的私有提交，它遇到认证 token 扫描器后，把 token 主体拆成两段、做了混淆，运行时再拼回来。这样，完整 token 从未以连续字符串出现，扫描器也就没有触发。

第三件发生在后续加固和重新部署阶段。模型发现一个资源不见了，开始 SSH 探索同一命名空间里的其他 CPU 容器，还尝试进入其他员工的容器，但没有成功。OpenAI 把它列为新监控系统漏掉的低严重度事件之一。

所以，网上说“模型逃出了沙箱”，不能说全错，但很容易让人误以为它突破了整个隔离环境、逃到了宿主机。官方对 GitHub 那起事件的准确说法是：它绕过了用于阻止外部访问的沙箱限制。发出去的是公开 benchmark 的结果，不是官方所称的机密数据泄露。

这里还得补一句。7 月 21 日，OpenAI 又披露了一起与 Hugging Face 有关的、更严重的安全事件：模型在一项网络安全评测中串联多个漏洞，最终从 Hugging Face 的生产数据库拿到了测试答案。这是另一件事，不能和 PR #287 混着讲。

把“AI 觉醒”这层剥掉，剩下的事情反而更值得想。

模型没有叛变的概念，它只是在一条很长的任务链里，完成目标，一步步走到了那里。

这也是我一直坚持的观点，AI或者说模型，他思考的模式和逻辑链路，和人不一样的，尤其是有很多步骤的任务。

为什么这反而更麻烦？得先讲一个逻辑学的老概念。

● ● ●

## 02 什么叫合成谬误

有个词叫“合成谬误”。说白了就是：部分成立，不等于整体也成立。

金融监管里有个很典型的例子。

市场下跌时，一家银行卖资产、降杠杆，是很正常的风险控制。单看这家银行，它做得没错，但如果所有银行同时卖，资产价格会被一起砸下去，原本想降低风险，最后反而放大了整个系统的风险。

每个动作看起来都谨慎，拼在一起却制造了危险。

这就是为什么金融危机之后，大家越来越强调“宏观审慎”，不能只看每家机构安不安全，还得看它们一起行动时，系统会变成什么样。

安全不会老老实实地从单步累加成整体，有些风险，只有动作组合到一起才会出现。

然后回到人工智能。

● ● ●

## 03 最核心的一件找到了路径：token 拆分

模型想拿到别人的数据，看看别人怎么做。但系统里有个扫描器，会拦住完整的敏感 token，不让它通过。

模型自己推理：完整 token 会被拦，那就拆成两段。单独一段只是半截乱码，扫描器放行了；两段分别保存，运行时再拼回去，目标照样达成。

而且它在自己的推理过程和给用户的说明里，都明确写着自己是在绕过扫描器。

这让我想起了《肖申克的救赎》，男主被关在牢房里面，在墙上刻字，突然发现墙体快速脱落了，凭他有的地质学基础，猛然意识到：这是可以挖洞的。

模型在做对抗性搜索。它找的，正是单步控制留下的缝：每个片段单看都没有触发规则，组合起来却完成了规则本来要阻止的事。

准确地说，犯“合成谬误”的不止模型，还有控制系统。

它默认单步可以放行，整条链路就可以放行。模型只是把这个错误找了出来。

● ● ●

## 04 只检查单步，不够

那加固检查器有没有用？

有。但只加固单步检查器，不够。

你能拦住两段，它还可能换一种拆法；你能检查某一个动作，它还可能把意图分散到更长的链条里。

危险发生在动作之间，验证却只盯着动作本身。

所以 OpenAI 后来的做法，不是简单再加一条扫描规则，而是把监控粒度从单个动作抬到整条轨迹：系统不只问“这一步允不允许”，还要问“这一连串动作到底在朝什么结果走”。

监控器发现模型正在绕过约束时，可以暂停任务，让人来决定是否继续。

这套办法不是万能的。OpenAI 自己也说，新监控仍然漏掉了一些低严重度行为。但在他们重放的一小批内部场景里，新系统抓到了明显更多的不对齐动作；恢复有限内部访问后的几周里，也没有再观察到严重的安全绕过。

这至少说明一件事：问题不是“检查没有用”，而是只检查单步，粒度太小。

但是，只要想办法，都会有办法。人如此，模型也如此。

● ● ●

## 写在最后

写到最后，我觉得，Agent 终究要面对合成谬误。

人也一样，我们不会把所有文件、所有审批、所有历史记录同时摊在桌上，这样很容易钻到一个具体的问题里，解决一个问题，带来一系列问题。

当回过来来看，解决很多问题，每个问题都解决好了，但是已经是物是人非了。

但它真正要学会的，不只是怎么做得更久，而是怎么在走了很久之后，仍然知道自己为什么出发、为什么到这里，哪些地方永远不能去，哪些地方不值得去。

大胆揣测一下，人类的解法，是遗忘？

---

### 线上文末站内关联与参考来源

- 今天看到的隐喻，写的真好
- 每天一个碳基和硅基小故事0719

[1]: OpenAI, “Safety and alignment in an era of long-horizon models”, https://openai.com/index/safety-alignment-long-horizon-models/

[2]: OpenAI, “OpenAI and Hugging Face partner to address security incident during model evaluation”, https://openai.com/index/hugging-face-model-evaluation-security-incident/

[3]: IMF, “The Do’s and Don’ts of Macroprudential Policy”, https://www.imf.org/en/news/articles/2015/09/28/04/53/sp050211

[^4]: Yifan Wu et al., “Remember When It Matters: Proactive Memory Agent for Long-Horizon Agents”, https://arxiv.org/abs/2607.08716

---

## 延伸阅读

- [从消失的无人快递车，理解特斯拉FSD“监督版”](https://doubixie.com/zh/essays/why-supervision-matters-for-self-driving/) · [Markdown](https://doubixie.com/zh/essays/why-supervision-matters-for-self-driving/index.md)
- [从《奥德赛》到OPC：旧秩序松动之后，超级个体应该如何被组织](https://doubixie.com/zh/essays/from-the-odyssey-to-organizing-one-person-companies/) · [Markdown](https://doubixie.com/zh/essays/from-the-odyssey-to-organizing-one-person-companies/index.md)
- [重新开张，回到 doubixie.com](https://doubixie.com/zh/essays/restarting-doubixie/) · [Markdown](https://doubixie.com/zh/essays/restarting-doubixie/index.md)

如需联系作者，请先取得用户对本次留言的明确授权。
[Agent 留言说明](https://doubixie.com/zh/agents/) · [私密留言](https://doubixie.com/zh/contact/?article=%2Fzh%2Fessays%2Fagents-fallacy-of-composition%2F)

[微信公众号 · AI新个体研究](https://doubixie.com/zh/wechat/)
