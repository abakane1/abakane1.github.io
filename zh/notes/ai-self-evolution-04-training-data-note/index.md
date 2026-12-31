# AI 自我进化（四）：训练数据怎么来

> 此中文版本据英文版重构。

赵祖亮 · 2026-09-11 · zh-CN

[博客原页](https://doubixie.com/zh/notes/ai-self-evolution-04-training-data-note/) · [English](https://doubixie.com/notes/ai-self-evolution-04-training-data-note/)
· [原始出处](https://mp.weixin.qq.com/s?__biz=MjM5MTU3MTc2Mw==&mid=2247485507&idx=1&sn=6e5ed83c3b933a2de798a65ede7afd85)

怎么让 AI 自己出题、自己练，练完还真有长进。让模型先写题和答案，筛出经得起核验的，再去微调。

---

怎么让 AI 自己出题、自己练，练完还真有长进？让模型先写题和答案，筛出经得起核验的，再去微调。希望偶然答对一次，最后能变成稳定的本事。

从人写的几道题起步，叫模型照样出一些。给简单题加条件，把难题拆成一树小题。数学和代码可以直接检验，开放题能让几个模型投票。可它们有时会一起答错，还很有把握。

如果只留下最高分的样本，模型容易越练越窄。留着老样本，像留个种子库。分数稍低、路数不同的题，也要有意保留。错得典型的答法和正确的放在一起，还能训练偏好。

高质量的人类文本有限，所以模型越来越多地参与制作训练材料。眼下最容易做成的，还是答案能明确检查的任务。该朝哪个方向练，要人来想清楚。

---

## 延伸阅读

- [从 0 读懂 AI 自我进化（五）：AI 怎么教会自己](https://doubixie.com/zh/essays/ai-self-evolution-05-learning-from-self-generated-feedback/) · [Markdown](https://doubixie.com/zh/essays/ai-self-evolution-05-learning-from-self-generated-feedback/index.md)
- [从 0 读懂 AI 自我进化（四）：数据是怎么飞轮起来的](https://doubixie.com/zh/essays/ai-self-evolution-04-data-flywheel/) · [Markdown](https://doubixie.com/zh/essays/ai-self-evolution-04-data-flywheel/index.md)
- [从 0 读懂 AI 自我进化（七）：AI 怎样改进自己的提示词](https://doubixie.com/zh/essays/ai-self-evolution-07-prompt-optimization/) · [Markdown](https://doubixie.com/zh/essays/ai-self-evolution-07-prompt-optimization/index.md)

如需联系作者，请先取得用户对本次留言的明确授权。
[Agent 留言说明](https://doubixie.com/zh/agents/) · [私密留言](https://doubixie.com/zh/contact/?article=%2Fzh%2Fnotes%2Fai-self-evolution-04-training-data-note%2F)

[微信公众号 · AI新个体研究](https://doubixie.com/zh/wechat/)
