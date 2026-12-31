# 为什么人的组织正在扁平，但人 + Agent 好像是层级制度更好？

赵祖亮 · 2026-12-13 · zh-CN

[博客原页](https://doubixie.com/zh/essays/why-agent-teams-need-a-coordinator/) · [English](https://doubixie.com/essays/why-agent-teams-need-a-coordinator/)
· [原始出处](https://mp.weixin.qq.com/s/WR181P66RA3LCmj2vEBjcD3UFFG8KPFpoCH43HKAEEG5P3Ve1KWD3qD3w3QD0X7Dll4InF6B41m)
· [专题导读](https://doubixie.com/zh/topics/working-with-agents/)

人要是同时跟十几个 Agent 聊天，很快就成了传话筒。我用一个主窗口拆任务、做核查，自己守住定目标、做取舍和最后拍板这几步。

---

你好，我是赵祖亮。

最近我一直在测试谷歌主推的 /swarm 模式。

2026 年 11 月 10 日，谷歌在发布 Gemini 4 Carbon 时正式公告推出 Antigravity 里的 /swarm（预览版）。[1]

在 Google Cloud 开发者布道师 Kaz Sato 实测的 2.37 版界面里，这套模式甚至配了一张 Hive View（蜂巢视图）——正中间的六边形坐着一个协调者，周围一圈六边形是各司其职的执行者，哪只“工蜂”干完活，对应的格子就亮成绿色。[2]

![Antigravity 2.37 的 /swarm 蜂巢视图](https://doubixie.com/essays/why-agent-teams-need-a-coordinator/figure-01.png)

*图1｜Antigravity 2.37 的 /swarm 蜂巢视图。Kaz Sato 实测回放原图局部，Google Cloud - Community，2026 年 12 月 3 日。*

大白话，就是层层分解，逐步完工：

你发出一句话指令，

主对话就自动变成协调者，自己不直接改代码，专门负责把大活拆干净、划出每个人的文件边界；

下面拉起一群具名执行者（比如 @parser、@api-tests、@docs），默认共用主会话的模型和目录，但可以按需给不同角色指定不同模型（比如用推理更强的 Carbon 做协调和对抗验证，用更轻快的模型做并行实现）[1]

通常每两到四个执行者还会配一个 @verifier 对抗质检员，专门跑测试、质疑 diff，外加一个 @monitor 盯着全队有没有卡死；

Agent 之间不能私聊，派活、提问、交差全贴在同一块公开消息板上，休眠等待时不烧 token。[2]

看着这张“蜂巢图”，再对照前几天（12 月 3 日）刚挂上 arXiv 的那篇 92 页预印本《NatureSwarm》[3]，我突然冒出一个挺有意思的念头。

谷歌这套名字叫 Swarm、界面画成蜂巢的系统，拆开骨子一看，依然是“人定目标 → 协调者拆任务 → 执行者并行干活 → 专职质检员审核”的清晰层级。

我自己日常做研究、查资料、核对稿件，兜了一圈最顺手的也是这套路子：一个主窗口对齐目标，拆出去让别的 Agent 专门深挖和独立核查，最后再由我来把关拍板。

想想其实还挺有趣的。

人的组织正在扁平，不少公司都在压减中间管理层，为什么轮到人和 Agent 凑到一起干活，反而好像是层级制度更好用？

---

要回答这个问题，得回到第一性原理，先看清楚人类组织里的“扁平”到底在解决什么问题。

人本身是有硬边界的：一个人没法长时间、高强度地同时处理太多条线。

所以过去大公司才搭起了层层汇报的金字塔。可层级一多，麻烦就来了——层层传达的背后，躲不开人与人之间的各种摩擦。

人不是纯粹的执行机器，坐在一个管理位置上，终究会考虑自己在这个位置上的得失、优缺点，以及自身存在的价值。

怕被架空、要证明自己有用、怕担责、汇报时留三分余地，这些都是人性里再正常不过的东西。

每多一层中间人，信息就多过滤一遍，节奏就多慢一拍。

所以人类公司推扁平化，本质上是在拿结构减法，去消解这层“人管人”的摩擦。

Gallup 2026 年 1 月发布的美国职场调查显示，管理者平均直属人数从 10.9 人涨到了 12.1 人，但中位数依然稳在大约 5 到 6 人；[4]

Amazon 要求把非管理岗位员工与经理之比至少提高 15%，希望缩短决策链、让决定离执行更近；[5]

Meta 提出减少管理层级，同时仍表示通常不希望一位经理带超过 10 个直属。[6]

扁平化并不是不要管理，而是受不了中间层带来的沟通损耗和位置博弈。

![美国管理者直属团队规模](https://doubixie.com/essays/why-agent-teams-need-a-coordinator/figure-02.png)

*图2｜美国管理者直属团队规模。Gallup，Jim Harter，2026 年 1 月 13 日，原文两处摘取放大。*

但到了 AI 身上，这个底层前提彻底变了。

AI 是被设计出来的。某种意义上，它没有人类那些需要顾虑的社会因素——它不在乎面子，不计较功劳归谁，也不需要为了证明“我这个中层很重要”而故意加一道审批。

它天生就是去执行、去完成任务的，它的出发点和做出的很多选择，都是单纯为了把任务完成。

当参与协作的各方，目标都高度纯粹地指向“完成任务”时，沟通成本就会降到一个极低的水平。

只要你把任务和边界说清楚，它就直接干活。更有意思的是，Agent 和 Agent 之间的沟通，甚至比人和人之间更容易对齐——它们可以用结构化消息、代码 diff、状态清单这些高度直接的方式高效协作，几乎没有寒暄、试探和推诿。

正是因为 AI 抽干了人类层级制里最昂贵的“社会摩擦”，层级结构到了这个时代，反而重新变得轻巧、简单起来。

![两种组织结构各自解决的摩擦](https://doubixie.com/essays/why-agent-teams-need-a-coordinator/figure-03.png)

*图3｜两种组织结构各自解决的摩擦。作者整理绘制。*

---

摩擦变低了，那反过来想：既然沟通这么便宜，人直接扁平地对接 N 个 Agent，不设中间协调层，行不行？

真用过的人都知道，那样会非常累。

人机协同的时代，如果由一个人扁平地直接去跟十几个 Agent 一对一沟通，光是来回聊天、切换上下文、核对进度、补齐前提，聊天开销就大到让人精疲力竭。

你本来是想找工具替自己干活，结果反过来成了十几个窗口的专职传话筒。

而如果干脆撒手不管、让一群 Agent 自己平起平坐去自治，一线工程团队和实验也已经撞过墙。

Cursor 工程师 Wilson Lin 在 2026 年 1 月复盘过他们的早期原型：一群同级 Agent 共看一份共享文件、自己认领任务并加锁更新，结果锁被长时间占用或忘记释放，就算锁机制正常运转，团队自报 20 个并发 Agent 的有效吞吐也只剩大约 2 到 3 个；换成乐观并发控制后，Agent 又普遍专挑风险低、改动小的活，硬骨头没人认领。后来改成分工明确的规划者、执行者、裁定者，团队报告在接近一周的浏览器实验里跑通了数百个 Worker 并行。[7] 《NatureSwarm》也测过“全员大群”的代价：1,024 架无人机（Gemini 2.5 Flash-Lite，双世界均值）全在同一块消息板上自由发帖、读全板，单局成本飙到 37.62 美元，救援率只有 70.8%；相比之下，有边界约束的本地机制只要 1.94 美元（全员大群贵了约 19 倍），救援率反而达到 81.4%。[3]

![Cursor 对规划者、执行者和裁定者的分工说明](https://doubixie.com/essays/why-agent-teams-need-a-coordinator/figure-04.png)

*图4｜Cursor 对规划者、执行者和裁定者的分工说明。团队复盘自述，Wilson Lin，2026 年 1 月 14 日，原文摘取放大。*

![NatureSwarm 第 5 页图 2f、第 57 页补注 14 表格局部](https://doubixie.com/essays/why-agent-teams-need-a-coordinator/figure-05.png)

*图5｜NatureSwarm 第 5 页图 2f、第 57 页补注 14 表格局部。1,024 架模拟无人机，Gemini 2.5 Flash-Lite，两种模拟世界均值，成本按单局 API 标价。*

所以我之前写过很多次：人机协同里，你真的需要一个“助手 Agent”站在你前面，由它去拆任务、去调度和挑战下面那一排干活的 Agent，而人只守住最关键的节点。

[智能体时代，我忽然理解了定时任务的重要性](https://doubixie.com/zh/essays/why-cron-jobs-matter-in-the-agent-era/)

在这个框架里，有两件事特别关键。

第一，一定要挑一个足够强的好模型来当这个主控协调者，这对整个 Agent 团队来说才是真管用。而且用久了你会发现，不同模型和 Agent 的“性格”其实不太一样——有的擅长深度思考、拆架构和挑毛病，有的轻快便宜、适合并行干执行活。把它们按性格配成套，工作模式其实非常有意思：就像谷歌 /swarm 支持把最强的 Carbon 配在协调和对抗验证这类高杠杆位置，把并行实现交给更轻快的模型；[1] 《NatureSwarm》的模拟里也给出两组耐人寻味的数据——在 16 架的演化模拟中，使用强模型（Gemini 4 Argon）的种群保留了中心协调者；另在 64 架需要跨区支援的耦合模拟中，通信正常时，带规划器辅助的中心方案救出 79.1% 的待救援者，高于纯本地方案的 73.3%（当然，一旦基站失声，中心方案也会跌回 56.5% 对 72.5%）。[3]

![NatureSwarm 第 51 页补注 10 原表局部](https://doubixie.com/essays/why-agent-teams-need-a-coordinator/figure-06.png)

*图6｜NatureSwarm 第 51 页补注 10 原表局部。64 架跨区耦合模拟，Gemini 2.5 与 3.1 Flash-Lite，32 局均值。*

第二，人把精力收回来，只抓真正不可替代的关键节点——起念头、定目标、做取舍、守底线、最后拍板。像 GitHub Copilot cloud agent 的官方安全文档把这条线划得很死：云端 Agent 可以发起草稿 PR（拉取请求），但不能自行标成 Ready for review，也不能批准或合并，最终审查和合并权必须留在人手里。[8] 现在的工程实践已经慢慢证明，把“人抓关键节点 → 强助手主控调度 → 隔离执行与质检”这套路线跑顺、扩大出去，是完全可行的。

![GitHub Docs 对 Copilot cloud agent 草稿 PR 的审查、批准与合并权限规定](https://doubixie.com/essays/why-agent-teams-need-a-coordinator/figure-07.png)

*图7｜GitHub Docs 对 Copilot cloud agent 草稿 PR 的审查、批准与合并权限规定。官方原文摘取放大，2026 年 12 月 8 日核验。*

---

回头再看开头那个反差，底层的逻辑其实特别一致。

人的组织正在扁平，是为了甩掉人与人之间的位置摩擦；人加 Agent 走向层级，是因为 AI 抽干了这层社会摩擦，而人的精力边界又决定了我们离不开一个强有力的“助手主控”站在前面替我们调度与过滤。

事情到了这一步，反而变简单了——人不用再陷在没完没了的群聊和微管理里，只要把关键节点控制好就行。

[人机协同要起个念头，打开眼界，拿定主意](https://doubixie.com/zh/notes/human-ai-collaboration-spark-horizon-decision/)

至于再往后一步：一个人带 Agent，或者一个主控模型带执行者，到底带多少个最合适？超过多少，层级结构自己也会撞上天花板？

篇幅有限，这个问题，再开一篇。

## 相关旧文

[别给AI分工，给AI定目标](https://doubixie.com/zh/notes/give-agents-goals/)

[Agent终究要面对合成谬误](https://doubixie.com/zh/essays/agents-fallacy-of-composition/)

[你希望你的 Agent 一直在线吗？](https://doubixie.com/zh/essays/should-your-agent-always-be-online/)

## 资料来源

1. The Antigravity Team，Google Antigravity Blog，Gemini 4 Carbon and /swarm（2026-11-10） <https://antigravity.google/blog/gemini-4-carbon-in-google-antigravity/>
2. Kaz Sato，Google Cloud - Community，Agent swarm development with Antigravity, Part 1: why swarms, and what /swarm offers（2026-12-03） <https://medium.com/google-cloud/agent-swarm-development-with-antigravity-part-1-why-swarms-and-what-swarm-offers-966c7c860777>
3. Kunlun Zhu 等，NatureSwarm: Nature-Inspired Coordination for Large-Scale LLM Multi-Agent Systems（arXiv 预印本，2026-12-03） <https://arxiv.org/abs/2612.06455>
4. Jim Harter，Gallup，Span of Control: What's the Optimal Team Size for Managers?（2026-01-13） <https://www.gallup.com/workplace/700718/span-control-optimal-team-size.aspx>
5. Andy Jassy，Amazon 员工信，Message from CEO Andy Jassy: Strengthening our culture and teams（2024-09-16） <https://www.aboutamazon.com/news/company-news/ceo-andy-jassy-latest-update-on-amazon-return-to-office-manager-team-ratio>
6. Mark Zuckerberg，Meta，Update on Meta's Year of Efficiency（2023-03-14） <https://about.fb.com/news/2023/03/mark-zuckerberg-meta-year-of-efficiency/>
7. Wilson Lin，Cursor，Scaling long-running autonomous coding（2026-01-14） <https://cursor.com/blog/scaling-agents>
8. GitHub Docs，Risks and mitigations for GitHub Copilot cloud agent（2026-12-08 核验） <https://docs.github.com/en/copilot/concepts/security-governance-and-network-settings/risks-and-mitigations>

---

## 延伸阅读

- [智能体时代，我忽然理解了定时任务的重要性](https://doubixie.com/zh/essays/why-cron-jobs-matter-in-the-agent-era/) · [Markdown](https://doubixie.com/zh/essays/why-cron-jobs-matter-in-the-agent-era/index.md)
- [人机协同要起个念头，打开眼界，拿定主意](https://doubixie.com/zh/notes/human-ai-collaboration-spark-horizon-decision/) · [Markdown](https://doubixie.com/zh/notes/human-ai-collaboration-spark-horizon-decision/index.md)
- [大厂把 AI 收拢之后，能给技术多少时间？](https://doubixie.com/zh/essays/how-much-time-will-big-tech-give-ai/) · [Markdown](https://doubixie.com/zh/essays/how-much-time-will-big-tech-give-ai/index.md)

[订阅本专题 · RSS](https://doubixie.com/zh/topics/working-with-agents/rss.xml)

如需联系作者，请先取得用户对本次留言的明确授权。
[Agent 留言说明](https://doubixie.com/zh/agents/) · [私密留言](https://doubixie.com/zh/contact/?article=%2Fzh%2Fessays%2Fwhy-agent-teams-need-a-coordinator%2F)

[微信公众号 · AI新个体研究](https://doubixie.com/zh/wechat/)
