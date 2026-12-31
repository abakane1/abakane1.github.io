# 我眼中在 AI 时代，个人知识库怎么玩

赵祖亮 · 2026-07-08 · zh-CN

[博客原页](https://doubixie.com/zh/essays/personal-knowledge-bases-in-the-ai-era/) · [English](https://doubixie.com/essays/personal-knowledge-bases-in-the-ai-era/)
· [原始出处](https://mp.weixin.qq.com/s?__biz=MjM5MTU3MTc2Mw==&mid=2247484802&idx=1&sn=763e67c063929324b7fbecf637f08f2a)

所有东西扔给它——Kimi 帮你收，WorkBuddy 帮你找，Hermes 帮你关联。

---

Agent 年代了。所有东西扔给它——Kimi 帮你收，WorkBuddy 帮你找，Hermes 帮你关联。你问什么它答什么。每个产品都在说"我有记忆"。

久了之后我发现一件事：**文件全在 agent 那，我自己反而不知道在哪了。**

Agent 收得越好，你越不看。直到某天你想起"我好像存过一篇什么东西"，但想不起来在哪、当时还说了什么。它记得，你不知道。

但这不是最大的问题。最大的问题是——当你需要的不再是"找到某个文件"，而是**站远一点，看看自己到底在关心什么、缺了什么**——agent 帮不了你。

## 一、Agent 是导航，不是地图

你开车用导航。导航很好用："前方 200 米右转""已为您重新规划路线"。它是点对点的——从当前位置出发，把你带到下一个目的地。

但导航不会告诉你：这条路通到哪里，这片路网长什么样，你现在在城市里的什么位置。

有一天你把导航关了，打开地图。你看到整片路网——原来这条路连着那条，原来你一直在这一片打转，原来那边还有一大块你从来没去过的地方。

**Agent 是导航，地图是你需要自己去看的那个东西。**

它有一个专门的名字，叫 Big Picture——从高处俯瞰，看到整个结构。

人天生擅长这个。你打开自己知识库的关系图谱，一眼扫过去，那些密密麻麻的簇是你的主攻方向，孤零零飘着的节点是你想过但没深入的话题。两个簇之间应该有一条线但中间是空的——那是你的知识断点。

![配图 1：两个簇之间应该有一条线但中间是空的——那是你的知识断点](https://doubixie.com/essays/personal-knowledge-bases-in-the-ai-era/figure-01.png)

这时候你的脑子里会开始转：**为什么它们没有连上？它们之间是不是有关系？是不是该写一篇把它们连起来？**

这种事，agent 不会替你干。Agent 只会等你问了再答。它不会主动发现断点，更不会对着图谱揣测——"这两个靠得这么近，要不要试试看？"

揣测本身就有价值。

## 二、你需要定期看一眼地图

我的习惯是一周一次。不看内容，就看图谱。

特别忙的时候两三天看一次，不怎么忙一个月翻一次也行。不是去整理，不是去分类。就看。

看你这周长出了什么新节点、断了哪些连接、你是不是又在同一个地方打转。

久了以后你会发现一件有意思的事：原来世界长这样。

## 三、怎么开始

第一步，下载 Obsidian。不用介绍，满网都是教程。

第二步，把 Karpathy 的 LLM Wiki 方法扔给你的 agent。这是 K 神在 GitHub 上开源的一套提示词——告诉 agent 怎么读写你的知识库。Agent 强就用 Hermes，不强就用 WorkBuddy，都行。网上搜"Karpathy LLM Wiki"就有中文教程，不用从头写。把提示词拷进去，告诉 agent 用这套规则。

之后的事情分两个阶段。

**第一个阶段：你来筛，agent 来收。**

我不建议开个爬虫把素材直接倒进去，让 agent 自己去理解。那样你就把品味交出去了。

正确的做法是——花一点时间，看看摘要、看看关键词，凭你自己的判断决定这篇值不值得收。觉得有意思，把关键词扔给 agent，告诉它"去找这方面的东西"。Agent 搜回来之后，你再筛一轮，留下的让它归档。

你始终在把关。不是工作量的问题——是你得知道自己的知识库里有什么。

**第二个阶段：查缺补漏。**

过了一段时间，打开 Graph View。你会发现有些地方密密麻麻，有些地方稀稀拉拉。那片空白是信号——你缺这块的知识。

![配图 2：过了一段时间，打开 Graph View](https://doubixie.com/essays/personal-knowledge-bases-in-the-ai-era/figure-02.png)

这时候让 agent 去帮你找。告诉它：这个方向我看得不多，帮我搜一下相关的。搜回来你再看，觉得好的收进去，不好的扔掉。

不是你搜，是它搜。但收不收，你说了算。

## 四、人做人的事，Agent 做 Agent 的事

Agent 干的是搜索、关联、调用——战术层。你干的是看全局、找断点、定方向——战略层。

两件事不矛盾，恰恰是互补。Agent 帮你收好每一块拼图，你负责看整张拼图的样子。

---

Agent 的记忆会越来越强。导航会越来越精准。

但那条停下来看一眼地图的习惯，别交出去。

---

## 延伸阅读

- [有了 AI，为什么要经常整理知识库？](https://doubixie.com/zh/notes/why-organize-your-knowledge-base-in-the-ai-era/) · [Markdown](https://doubixie.com/zh/notes/why-organize-your-knowledge-base-in-the-ai-era/index.md)
- [AI时代，请珍惜你有限的好奇心](https://doubixie.com/zh/notes/protect-your-curiosity-in-the-ai-era/) · [Markdown](https://doubixie.com/zh/notes/protect-your-curiosity-in-the-ai-era/index.md)
- [龙虾一年了](https://doubixie.com/zh/notes/one-year-of-openclaw/) · [Markdown](https://doubixie.com/zh/notes/one-year-of-openclaw/index.md)

如需联系作者，请先取得用户对本次留言的明确授权。
[Agent 留言说明](https://doubixie.com/zh/agents/) · [私密留言](https://doubixie.com/zh/contact/?article=%2Fzh%2Fessays%2Fpersonal-knowledge-bases-in-the-ai-era%2F)

[微信公众号 · AI新个体研究](https://doubixie.com/zh/wechat/)
