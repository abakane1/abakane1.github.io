# Can AI Generate Its Own Training Data?

Zuliang Zhao · 2026-09-11 · en

[Canonical article](https://doubixie.com/notes/ai-self-evolution-04-training-data-note/) · [中文版](https://doubixie.com/zh/notes/ai-self-evolution-04-training-data-note/)
· [Source](https://mp.weixin.qq.com/s?__biz=MjM5MTU3MTc2Mw==&mid=2247485507&idx=1&sn=6e5ed83c3b933a2de798a65ede7afd85)

Models can write exercises and check answers. The hard parts are deciding what to keep and making sure the examples stay diverse.

---

How can AI write its own exercises, practice on them, and get better? Have the model write questions and answers, check which ones hold up, and use those to fine-tune it. The hope is to turn an occasional lucky answer into a skill it can use reliably.

Start with a few questions people wrote. Have the model make more along those lines, add constraints to make the easy ones harder, or split a difficult problem into a tree of smaller ones. Math and coding answers can be tested directly. On open-ended questions, you can have models vote, although they can still agree on an answer and be confidently wrong.

Keeping only the best examples can narrow what the model learns until it repeats itself. Keep older examples like a gene bank, and deliberately retain some that score a little lower but add variety. Even a known wrong answer can be valuable when paired with a correct one for preference training.

High-quality human text is in short supply, so models are increasingly asked to generate some of their training material. The approach works best so far where there's a clear way to check the answer. Which direction the model ought to improve is still for people to decide.

---

## Related reading

- [AI Self-Evolution 05: How a Model Can Learn From Its Own Feedback](https://doubixie.com/essays/ai-self-evolution-05-learning-from-self-generated-feedback/) · [Markdown](https://doubixie.com/essays/ai-self-evolution-05-learning-from-self-generated-feedback/index.md)
- [AI Self-Evolution 04: How the Training Data Flywheel Works](https://doubixie.com/essays/ai-self-evolution-04-data-flywheel/) · [Markdown](https://doubixie.com/essays/ai-self-evolution-04-data-flywheel/index.md)
- [AI Self-Evolution 07: How AI Can Improve Its Own Prompts](https://doubixie.com/essays/ai-self-evolution-07-prompt-optimization/) · [Markdown](https://doubixie.com/essays/ai-self-evolution-07-prompt-optimization/index.md)

Contact the author only with explicit user permission for this message.
[Agent contact guide](https://doubixie.com/agents/) · [Private message](https://doubixie.com/contact/?article=%2Fnotes%2Fai-self-evolution-04-training-data-note%2F)

[WeChat · AI新个体研究](https://doubixie.com/wechat/)
