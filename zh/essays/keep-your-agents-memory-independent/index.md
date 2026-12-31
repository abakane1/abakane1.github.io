# Agent 还没决出胜负，你应该先把记忆独立出来

赵祖亮 · 2026-08-30 · zh-CN

[博客原页](https://doubixie.com/zh/essays/keep-your-agents-memory-independent/) · [English](https://doubixie.com/essays/keep-your-agents-memory-independent/)
· [原始出处](https://mp.weixin.qq.com/s/Nwyx3oEzD1CkxNr_u5JAmg)
· [专题导读](https://doubixie.com/zh/topics/working-with-agents/)

这两天，豆包工作正式发布，AI 办公又热闹起来了。

---

> [微信原文](https://mp.weixin.qq.com/s/Nwyx3oEzD1CkxNr_u5JAmg)

这两天，豆包工作正式发布，AI 办公又热闹起来了。

前面有 WorkBuddy、千问办公，现在豆包也下场了。它们都在强调一件事：AI 不只回答问题，还可以直接完成调研、文档、表格、PPT 这些工作。

网上的安装教程和使用教程已经很多，这篇就不再写了。

![配图 1：前面有 WorkBuddy、千问办公，现在豆包也下场了](https://doubixie.com/essays/keep-your-agents-memory-independent/figure-01.png)

我先给大家看一张图。

这是我现在装着的七个 Agent。看起来像一支“AI 黑军团”。

有 Codex、ZCode、DSH、WorkBuddy、Hermes、Claude Code，还有刚来的豆包工作。

一下装这么多，好像有点夸张。但这张图背后，其实是我对现在这个阶段的一个判断：大家都还没有成熟，也都还在努力进化。

今天这个写代码好，明天另一个读长文更顺手；现在这个能操作本地文件，过几天新的产品又把办公和企业知识接了进去。

谁会留下，暂时还说不准。

那么在这个阶段，我作为一个使用方，应该怎么做？

我的办法很简单：保持开放，新的先装上，用起来再说。谁能干，谁就来干。

但有一件事不能跟着它们一起变。

这么多 Agent，应该接到同一套独立的记忆上。

● ● ●

## 01 记忆先独立出来

装得越多，这个问题越明显。

每个 Agent 都有自己的会话，也开始有自己的 Memory。用久以后，它会慢慢知道你的写作习惯，知道项目做到哪里，也知道你以前否定过什么方案。

如果这些东西只留在一个 Agent 里面，换工具就要重新介绍自己。

七个 Agent 各自记一份，最后很可能变成七个版本的我：有的知道我在写什么文章，有的还停在几个月前，有的记住了已经被纠正的错误。

所以我现在不太想在某一个 Agent 里苦心经营一套封闭的记忆。

Agent 可以继续换，记忆先独立出来。

这里还有另外一个原因：我也不想让某一个 Agent 知道我的全部。

它们没有必要同时知道我的所有项目、所有关系和所有历史。

所以“共用一份记忆”，不等于把全部记忆复制给每一个 Agent，让它们随便翻。

记忆独立以后，分配权仍然在我手里。所有 Agent 可以接入同一套记忆系统，但每次只取当前任务需要的那一部分。

我现在主要通过“按任务召回”来控制这件事，还不是一套已经做完的精细权限系统。真正敏感的内容，仍然要放进隔离的用户空间，不能只靠 Agent 自觉。

新的 Agent 来了，先读与任务有关的记忆再开始工作；任务做完以后，真正有长期价值的偏好、决定和经验，再写回同一个地方。

前一个 Agent 踩过的坑，后一个就不用从头再踩一遍。

● ● ●

## 02 给人看的知识库，未必适合 AI

[我眼中在 AI 时代，个人知识库怎么玩](https://mp.weixin.qq.com/s/UTz7PgUrqw2_SsMnr6sOnA)

之前写个人知识库时，我主要从人的角度考虑。传统的个人知识库，方便我们收集资料、打开笔记、建立连接，也可以站远一点看看自己到底在关心什么。

这些东西主要是给人看的。

AI 当然也能读 Markdown，能搜索这些文件。但能读，不等于这就是它最自然的记忆方式。

这让我想起最近世界人形机器人运动会上的天工 Omni。

它拿下了 400 米小型组冠军，最出圈的却是那个有点萌的“捂脸跑”：双手举在脸旁，身体前倾，一路往前冲。

![天工 Omni 的“捂脸跑”（图源：北京市科委、中关村管委会）](https://doubixie.com/essays/keep-your-agents-memory-independent/figure-02.gif)

这个姿势不是工程师照着人设计出来的。

团队最初教它的是正常摆臂跑。天工 Omni 在仿真环境里不断尝试以后，自己找到了更适合身体结构的办法。快速摆臂会增加肩部负载和能耗，它干脆把手放到脸旁，用腰和身体保持平衡。

人看起来有点奇怪，对机器人却可能更舒服、更有效率。

这个画面给了我一个启发。

我们为人设计的知识库，未必就是 AI 最顺手的知识库。目录怎样组织、什么内容应该先读、一次读多少、做完以后怎样写回，AI 可能需要自己的方式。

所以个人知识库继续给我自己看，AI 则需要一套更适合它检索、调用和持续更新的智能体记忆。

● ● ●

## 03 我的选择

我在几个智能体记忆方案里选了半天，目前用的是 OpenViking。

OpenViking 是字节跳动旗下火山引擎 Viking 团队发起并维护的开源项目。背后有大厂，至少让我放心一点，不太像一个不知道哪天就停更的小工具。

它可以自己部署，数据放在本地；模型也可以接本地 Ollama。把模型和依赖准备好以后，也可以做离线部署。开源版不需要账号、激活码，也没有软件授权费。

![OpenViking Studio 官方界面（图源：OpenViking GitHub）](https://doubixie.com/essays/keep-your-agents-memory-independent/figure-03.png)

具体怎么安装，这里也不展开。

都看了那么久了，不会的技术问题，相信我，交给 agent 去干。理解就好了，智能体就是给你干活的。

现在它对 Codex、Claude Code、Hermes、DSH、ZCode 等 Agent 都有相应的接入方式，跟着文档装上，让 Agent 自己读写就可以。

我真正想讲的，是一个不太为人知的小技巧。

这套智能体记忆支持多租户，可以把不同账户和用户的记忆隔离开。但在我自己的多 Agent 系统里，这个阶段我没有把每个 Agent 分成一个独立用户。

它们有不同的 Agent 名字，接入的是同一套记忆服务。

也就是说，Codex 留下的经验，Hermes 可以在需要时读；Hermes 做完任务写回的内容，下次 DSH 或 ZCode 也能按任务召回。

新的 AI 来了，我先做的不是重新跟它聊半天，而是让它去智能体记忆里读一下与当前任务有关的内容。

读完再开工。

里面留下的内容有时也很有意思。不同 Agent 会根据过去的会话，慢慢形成一些对我的观察，偶尔还会写出一小段“人物小作文”。

有一个 Agent 最后给我总结了一句：

> 一个用 AI 武装到牙齿的技术派智库研究者。

有点夸张，又不能说完全不准。

这些描述本身未必多重要，但它让我第一次很直观地感觉到：不同 AI 看到的，不再是七个互不相干的“我”。

它们在需要时，可以接上同一段连续的历史。

当然，我说的共享，只限于我自己使用的这些 Agent。家人、团队成员或者不同客户的数据，仍然应该用多租户隔离。不能为了互相学习，把所有人的记忆都混在一起。

● ● ●

## 04 写在最后：智能体记忆和个人知识库

那么，有了智能体记忆，还要不要个人知识库？

我觉得，还是要。

智能体记忆让 AI 了解完成任务所需的背景。个人知识库仍然是我自己看的地方，保存完整论文、文章、项目资料，以及我主动建立的知识连接。我目前使用的个人知识库软件是 Obsidian。

两者的用法不一样。

Agent 先从智能体记忆召回必要背景，需要完整证据时，再去个人知识库读原文。任务完成后，稳定偏好、明确纠正、关键决定和可复用经验写回智能体记忆；完整文档和知识脉络继续留在个人知识库。

已经反复验证的做事方法，我会再整理成 Skill。Memory 让它知道发生过什么，Skill 告诉它以后应该怎么做。

这套办法还不完善。

共享记忆会重复，也会过期。不同 Agent 写回来的内容，质量也不完全一样。有时旧错误和新纠正同时存在，下一次又把旧的捞了回来。

所以记忆也需要整理。重要内容要回到原文核实，错误和过期信息要及时修正。

不过在 Agent 还没有决出胜负的阶段，我觉得这个方向值得先做。

但不管最后是谁来干，都先让它读取完成任务所需的那部分记忆。

年纪大了，自己的记忆越来越不可靠，只好先把记忆放在自己手里，再按需分给七个 AI。或许有一天，数字人成熟人，就不用我这么折腾了。

OpenViking 我还会继续用，也推荐给同样在折腾多个 Agent 的朋友。

---

## 延伸阅读

- [别把 Agent 玩成一场场直播](https://doubixie.com/zh/essays/dont-turn-agent-work-into-a-live-stream/) · [Markdown](https://doubixie.com/zh/essays/dont-turn-agent-work-into-a-live-stream/index.md)
- [Agent的记忆，到底记住了什么？](https://doubixie.com/zh/essays/what-does-agent-memory-remember/) · [Markdown](https://doubixie.com/zh/essays/what-does-agent-memory-remember/index.md)
- [Agentic OS 开始落地：当 AI 真正在电脑里干活，存储又多了一重紧缺](https://doubixie.com/zh/essays/agentic-os-puts-pressure-on-storage/) · [Markdown](https://doubixie.com/zh/essays/agentic-os-puts-pressure-on-storage/index.md)

[订阅本专题 · RSS](https://doubixie.com/zh/topics/working-with-agents/rss.xml)

如需联系作者，请先取得用户对本次留言的明确授权。
[Agent 留言说明](https://doubixie.com/zh/agents/) · [私密留言](https://doubixie.com/zh/contact/?article=%2Fzh%2Fessays%2Fkeep-your-agents-memory-independent%2F)

[微信公众号 · AI新个体研究](https://doubixie.com/zh/wechat/)
