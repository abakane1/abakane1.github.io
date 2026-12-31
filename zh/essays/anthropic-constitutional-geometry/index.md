# Anthropic 又给了一个真发现，这次穿的是哲学西装

赵祖亮 · 2026-07-10 · zh-CN

[博客原页](https://doubixie.com/zh/essays/anthropic-constitutional-geometry/) · [English](https://doubixie.com/essays/anthropic-constitutional-geometry/)
· [原始出处](https://mp.weixin.qq.com/s?__biz=MjM5MTU3MTc2Mw==&mid=2247484826&idx=1&sn=a45065e3013274185fa6aa04846a4f2d)

对方一句话扔过来："这不就是快思考慢思考吗。

---

前两天跟人聊起 Anthropic 那篇新论文。对方一句话扔过来："这不就是快思考慢思考吗？AI 出现慢思考了？"

我当时就觉得不对。不是快慢思考的问题。那篇论文讲的是另一回事，而且比你想象的更有意思，也比你想象的更有套路。

---

## 一、是什么？Claude 脑子里，自发长出了一个结构

7 月 6 号，Anthropic 可解释性团队发了篇论文，标题有点绕：《可言说表征在语言模型中形成全局工作空间》。

![Anthropic 对全局工作空间研究的公开介绍](https://doubixie.com/essays/anthropic-constitutional-geometry/figure-01.png)

他们发现，Claude 在训练过程中，自己长出了一个没人设计过的结构。研究者用了一种叫 J-lens 的数学工具，去看这个区域里到底在干什么。

里面是什么？就是你在想事情的时候，脑子里那些没说出口的念头。

看不明白？我给你解释一下。

你有没有这种经历，做了一件蠢事的时候，脑子里面第一个冒出来的其实是一句骂娘（"靠"）。那才是你真正的意识。

Claude 这篇文章告诉你的，是一样的东西。给它一段有 bug 的代码，它在分析代码的时候，那个区域里显现了两个词："damn"和"failure"。它有判断。不是谁让它写的，是它自己的。

然后研究者把这个区域抹掉。抹掉之后，基础性工作都没事。但是多步推理，没了这个区域就做不出来了。

然后 X 上有人，已经在 Qwen 3.6 中复现了。

![配图 2：然后研究者把这个区域抹掉](https://doubixie.com/essays/anthropic-constitutional-geometry/figure-02.png)

某种意义上，这个可能是意识的雏形。

---

## 二、为什么是穿着"哲学"西装的发现

为什么说是穿上西装的？

第一，这篇论文发出来的同时，官网上就配了一篇博客解读。也就是说，不是论文发出来之后大家误读了。是身体和西装一起出厂，你拿到手就是穿好的。这里也要佩服他们，商业公司，这方面素养还是足的。

第二，就这个模型，很多人很难用到。你想用 Claude，还得先通过白名单。我觉得复现对于工程是一种很重要的事情，现在是卡着的，用上本身就变成了一个门槛。除了增加神秘感，但是毫无用处。

但是硬币的另一面，这可能是一个真发现。

联想一个事。Anthropic 很早就招了一大批哲学家进去，牛津的 Amanda Askell 带团队写了他们那套 AI 宪法，无害、诚实、有助。

一个商业公司，招一个哲学团队是要花钱的。真金白银投进去，说明他们认为这件事已经发生了，不是炒作，是他们真的相信自己做出了东西。所以才找哲学家进来，从哲学层面来评估、来验证。

哲学家进 AI 公司本身不是坏事，但你想想看，当一群熟悉意识理论的哲学家坐在研究团队里，看到这个结构的时候，第一反应会叫什么？所以才有了这些解释，有了大家的解读。

---

## 三、上一次，是数据西装

一个半月前，6 月 4 号，Anthropic 发了篇博客，说代码库 80% 都是 Claude 写的，工程师产出涨了 8 倍。

当时我就写过一篇。同样的套路——用自己的方式发出来，没有经过评议。一篇博客，直接告诉你：世界要变了。

上一次穿的是数据西装，告诉你 AI 有多能干活。这次换成了哲学西装，告诉你 AI 有多像人。布料不同，同一个裁缝。

但是我仍旧不喜欢他，你越把 AI 讲得危险，越只有你能控制它，安全不是目的，安全是壁垒。

也难怪杨立昆要喷他。

---

## 四、他为什么要这么做？

可能有几种原因，可能不对，也可能全对。

第一，IPO 确实需要故事。估值到了这个份上，不能闷头做技术。

第二，确实需要差异化。OpenAI 走了一条路，Anthropic 得走另一条：安全、可解释性、负责任，这些都是需要持续投入才能维持的品牌资产。

![配图 3：第二，确实需要差异化](https://doubixie.com/essays/anthropic-constitutional-geometry/figure-03.png)

但个人觉得，第三种可能性最大：是创始人的信念。他们真的觉得自己在做文明级别的事情。

但是我觉得，意识到自己在做文明级别的事，才应该意识到，控制是有限的。不是要规定 AI 什么能说什么不能说，而是要创造一个环境，让 AI 能够正确认识到现实，了解真实的情况。

这里我还是赞同马斯克。

但问题是，你抱着安全的名义去做这些事情的时候，事情就变味了。

---

## 五、静待其变

天才都是难以理解的，能理解的，本就不是天才。天才都是有争议的。

维特根斯坦是这样，乔布斯也是。有人疯狂喜欢他，有人疯狂恨他。能同时让人恨和让人喜欢，那才是天才可能有的样子。

Anthropic 是不是天才公司？不知道。但至少现在，他有全世界领先的模型，有着惊艳的表现。

他让人不舒服的那部分，和他真正牛逼的那部分，是同一件事的两面。放下傲慢，不着急去下定论，试着努力的了解他。有机会，亲自去体验一下他。

---

[你信过那个从口袋里掏出 iPhone 的男人。现在，还有两个。](https://mp.weixin.qq.com/s?__biz=MjM5MTU3MTc2Mw==&mid=2247484489&idx=1&sn=a95d6ce4a5f3b251191bd4c538c6a668&scene=21#wechat_redirect)

---

**来源：**

Anthropic Transformer Circuits Thread, "Verbalizable Representations Form a Global Workspace in Language Models" (2026-07-06), https://transformer-circuits.pub/2026/workspace/index.html

Anthropic 招哲学团队：36kr 报道，Amanda Askell 牵头撰写 AI 宪法，https://www.36kr.com

---

## 延伸阅读

- [Anthropic买燃气发电机：电从运营成本变成了资产](https://doubixie.com/zh/essays/anthropic-turns-power-into-an-asset/) · [Markdown](https://doubixie.com/zh/essays/anthropic-turns-power-into-an-asset/index.md)
- [当AI开始写AI，我该信几分？](https://doubixie.com/zh/essays/how-far-should-we-trust-ai-building-ai/) · [Markdown](https://doubixie.com/zh/essays/how-far-should-we-trust-ai-building-ai/index.md)

如需联系作者，请先取得用户对本次留言的明确授权。
[Agent 留言说明](https://doubixie.com/zh/agents/) · [私密留言](https://doubixie.com/zh/contact/?article=%2Fzh%2Fessays%2Fanthropic-constitutional-geometry%2F)

[微信公众号 · AI新个体研究](https://doubixie.com/zh/wechat/)
