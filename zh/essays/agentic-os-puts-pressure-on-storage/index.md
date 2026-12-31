# Agentic OS 开始落地：当 AI 真正在电脑里干活，存储又多了一重紧缺

赵祖亮 · 2026-08-22 · zh-CN

[博客原页](https://doubixie.com/zh/essays/agentic-os-puts-pressure-on-storage/) · [English](https://doubixie.com/essays/agentic-os-puts-pressure-on-storage/)
· [原始出处](https://mp.weixin.qq.com/s/SVkIYfhAYmT_e38fRtrfqQ)

之前的文章说过，大模型分两种用法：chat 和 agentic。chat 是你问一句它答一句；agentic 是你给个目标，它自己连续调工具、连续操作，把事办完。

---

> [原文链接](https://mp.weixin.qq.com/s/SVkIYfhAYmT_e38fRtrfqQ)

---

【引子】

各位好，我是赵祖亮。

这一篇，聊聊 Agentic OS 的产业化进展。

之前的文章说过，大模型分两种用法：chat 和 agentic。chat 是你问一句它答一句；agentic 是你给个目标，它自己连续调工具、连续操作，把事办完。今天业界的主流判断是：真正吃饭的能力在后者。李飞飞说过，未来几年的主流形态是"目标进、结果出"的 Agentic AI；Anthropic 说"30%的代码很快会由 AI 自己写完"。

但 agentic 有个特点：**AI 需要真正在电脑里干活**。它不是回你一句话就完事，而是要调浏览器、跑代码、改文件、装依赖。

所以这就引出一个问题：今天的电脑，尤其是底层的 CPU 和 OS，是给 AI 设计的吗？

正好，最近的 3 条重要新进展，加上 2 条我们跟踪了一段时间的趋势线，都指向同一个答案：**不是。所以，整个产业正在行动。**

这三条新进展分别是：

- 微软在 Windows Build 2026 宣布了 Windows intelligence runtime；
- 谷歌把 Android 重构为 intelligence OS，底层直接换成 Gemini；
- 英伟达发布了 Vera，第一颗"Agentic AI CPU"。

今天这篇，就把这三条新进展串起来讲：为什么它们几乎同时发生？它们对存储行业意味着什么？以及普通人和普通企业该怎么看？

这里预告一句结论：**Agentic OS 的落地是 GPT 时刻在系统层的重演**。当年 GPU+CUDA 把"训练"变成商品；今天 CPU+OS+memory hierarchy 正在把"干活"变成商品。

【01】第一条进展：微软说，要把 Windows 变成 AI 的工位

先看微软。

在 Windows Build 2026 上，微软宣布把 Agentic OS 直接带进 Windows：

- Windows intelligence runtime：140亿参数模型直接进系统，普通 app 一行代码就能调用本地推理；
- AppFunctions：让 app 自己"发现"手机上的 AI 能力并直接调用——手机 app 不再是"图标"，而是智能体可用的"资源"；
- 体系里还包含 Windows Foundry 和 Agent Workspace。

这几个名词有点密。说白了，微软在做一件事：**把 Windows 的应用体系，从"给人用的 app"改成"给 AI 用的工具"**。

以前 app 的定义是：一个图标，等人点开。现在 app 的定义变了：一组能力，等 AI 调用。这就是 AppFunctions 的本质——"app 变成函数"。

你看，李飞飞说的"目标进、结果出"，微软已经在操作系统层给它铺路了。

【02】第二条进展：谷歌说，Android 底层换成 Gemini

谷歌的动作更大。

谷歌宣布把 Android 重构为 intelligence system：**Android 11 之后最大的架构变化——操作系统本身开始内嵌 AI 模型（Gemini），让整个系统变成 AI-first 的运行时**。

官方说得很直白：这不是加个 AI 助手，而是 OS 本身变成 AI 的运行时。配套的动作还有：

- AppFunctions：跟微软同名，同一个概念——app 的能力对 AI 开放；
- Halo：给 Android 的 AI 任务专门开一块调度保护区域；
- Project Moohan：Android XR 头显，头显是天然的 agentic 设备。

其中 Halo 值得多说一句。它是系统里专门划出来的一块区域，AI 的任务在里面跑，有专门的调度和保护。这个思路很有意思：CPU 和 OS 开始承认"AI 任务不是普通任务"。

你看，两家巨头的动作是同构的：**操作系统开始把 AI 当一等公民**。

【03】第三条进展：英伟达说，我做了第一颗 Agentic CPU

如果说微软和谷歌在软件层行动，英伟达在硬件层动手了。

英伟达发布了 Vera——官方称第一颗 Agentic AI CPU。产品页上说得很清楚：

- "The CPU for Agents"；
- 内存带宽 1.2TB/s（LPDDR5X）；
- 单机架可跑 22,500 个 agentic 环境。

*▲ Vera CPU 产品页*

这几个数字什么概念？我查了下行业数据。TrendForce 预计 2026 年一季度 DRAM 行业营收环比暴涨 81%，其中合约价涨 93–98%[2]。价格涨这么凶，说明需求是真的。

而且注意，这颗 CPU 的卖点是**内存带宽**，不是算力。Vera 的设计哲学就是：agentic workload 的瓶颈在数据吞吐，不在计算。1.2TB/s 的内存带宽、22,500 个并发环境，都是在说：一颗 CPU 能同时"喂饱"多少个 AI 员工。

这跟我们跟踪的另一条线完美对上了。

【04】趋势线一：Agent 的胃口，长在内存上

这条线我们之前专门写过（见"Agent 内存经济学"研究档案）：学界已经系统性测量过 AI Agent 的资源行为[1]。拿 144 个真实编程任务，让 Agent 在沙箱里干活，逐秒记录资源用量。结论：

- Agent 一半以上时间花在 OS 层（初始化、跑测试、装依赖），真正的"推理"只占 40% 多；
- 内存是并发瓶颈，不是 CPU：Agent 平时占 185MB 左右，一干活就冲到 GB 级，峰值/均值比最高 15.4 倍；
- 因为内存波形像"心跳图"一样脉冲式起伏，云服务商只能按峰值预留，浪费巨大。

这就是"Agent 内存经济学"：**云厂商赚的是 token 钱，亏的是内存钱**。Vera 那 1.2TB/s 内存带宽，就是冲着这个痛点去的。

【05】趋势线二：容器化之后，该 OS 原生化了

第二条趋势线，来自系统学术界。

SOSP（系统研究的顶会）连续两年开 "OS for AI Agents" 的研讨会[3]。注意，这不是 AI 会议，是操作系统会议——搞内核的人进场了。

同时，Linux 已经把可编程调度器（sched_ext）合入主线[6]。

为什么？因为学界测量发现，传统容器隔离对 Agent 是错配的：粒度太粗、响应太慢。Agent 需要 OS 原生的细粒度资源管理。

历史在这儿走了一个轮回。十几年前，Linux 内核加了控制组和命名空间，2013 年 Docker 把它们打包成容器，再往后是 Kubernetes，一条万亿级的产业。**容器化是 OS 对"微服务"的回应；今天 OS 对"AI Agent"的回应，刚开始。**

一句话：容器之后，是 Agentic OS。

【06】存储的新变量：三层需求叠加

好，现在把镜头切到存储行业。对存储来说，Agentic OS 意味着什么？

我的判断：三层需求叠加。

第一层：**推理内存的持续紧缺**。Gemini 进 Android、140亿模型进 Windows，意味着推理从云端转向本地。本地设备的存储容量和带宽，第一次成为 AI 的瓶颈。HBM、企业级 SSD 的紧缺周期会拉长。

第二层：**Agent 沙箱的容量需求**。每个 Agent 沙箱占 185MB 起步、干活冲到 GB 级[1]，Vera 单机架 22,500 个环境——你乘一下，这就是 DRAM 的新增需求。

第三层：**快照与状态持久化**。这是最新也最容易被忽视的一层。Agent 的"状态"越来越值钱——记忆、上下文、工具调用历史。快照技术成为新刚需：沙箱要能"冻结-恢复"，snapshots to cold storage 已经成为 Agent 平台的标配[5]。

我之前写过"记忆是 AI 的存储刚需"（见"Agent 记忆经济学"）。现在加上执行层：**记忆是存量，执行是增量**。Agentic OS 把执行层也变成了存储需求。

【07】对中国产业链意味着什么

最后聊聊中国。

这一轮 Agentic OS 的产业分工里：美帝定标准（微软谷歌英伟达），中国做应用和硬件。而应用和硬件，恰好都是存储需求的最直接来源。

对中国产业链的推论：

- 存储模组厂（江波龙、佰维）：企业级和端侧需求都会涨；
- 主控芯片（联芸、得一微）：Agent 设备的存储协议栈要重做；
- 企业级 SSD（大普微）：数据中心快照与状态持久化的新增需求。

注意，这是产业趋势梳理，不构成任何投资建议。

而对我们每个用 AI 的人：Agentic OS 的落地速度，可能比大多数人预期的快。我日常用的 WorkBuddy、ZCode、Codex，本质上已经是 Agentic OS 的雏形——它们已经在你电脑里"开工"了，只是还没拿到"户口"。

【结尾】

存储研究这条线，我越跟越觉得有意思：

**芯片层在卷算力，系统层在卷内存带宽，应用层在卷快照**——AI 这场仗，打到今天，弹药库开始往存储搬。

Agentic OS 不会是某个"发布会时刻"。它会像水漫过石头一样，先从手机和 PC 的运行时开始，漫到企业级的沙箱和快照，最后漫到整个存储供应链。

上面几条产业链线索，后续会持续跟踪。下一篇，继续聊。

（个人研究记录，不构成投资建议。数据核对由 AI 协助完成，来源如下。）

[1] AgentCgroup 论文，arXiv:2602.09345 — https://arxiv.org/abs/2602.09345
[2] TrendForce DRAM 预测 — https://www.trendforce.com/presscenter/news/20260310-12657.html
[3] AgenticOS Workshop @ SOSP 2026 — https://os-for-agent.github.io/
[5] Modal Sandboxes 文档 — https://modal.com/docs/guide/sandbox
[6] sched_ext（Linux 可编程调度器）文档 — https://docs.kernel.org/scheduler/sched-ext.html

---

## 延伸阅读

- [Agent 还没决出胜负，你应该先把记忆独立出来](https://doubixie.com/zh/essays/keep-your-agents-memory-independent/) · [Markdown](https://doubixie.com/zh/essays/keep-your-agents-memory-independent/index.md)
- [Agent的记忆，到底记住了什么？](https://doubixie.com/zh/essays/what-does-agent-memory-remember/) · [Markdown](https://doubixie.com/zh/essays/what-does-agent-memory-remember/index.md)
- [AI时代，请珍惜你有限的好奇心](https://doubixie.com/zh/notes/protect-your-curiosity-in-the-ai-era/) · [Markdown](https://doubixie.com/zh/notes/protect-your-curiosity-in-the-ai-era/index.md)

如需联系作者，请先取得用户对本次留言的明确授权。
[Agent 留言说明](https://doubixie.com/zh/agents/) · [私密留言](https://doubixie.com/zh/contact/?article=%2Fzh%2Fessays%2Fagentic-os-puts-pressure-on-storage%2F)

[微信公众号 · AI新个体研究](https://doubixie.com/zh/wechat/)
