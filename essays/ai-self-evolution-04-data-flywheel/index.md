# AI Self-Evolution 04: How the Training Data Flywheel Works

Zuliang Zhao · 2026-09-11 · en

[Canonical article](https://doubixie.com/essays/ai-self-evolution-04-data-flywheel/) · [中文版](https://doubixie.com/zh/essays/ai-self-evolution-04-data-flywheel/)
· [Source](https://mp.weixin.qq.com/s?__biz=MjM5MTU3MTc2Mw==&mid=2247485493&idx=1&sn=b7d3cf4dec0d1051662d4107495b904d)
· [Topic guide](https://doubixie.com/topics/ai-self-evolution/)

Writing examples is only one job. AI systems also have to verify, retain, and reuse the right examples to learn from them.

---

The previous piece ended with a working definition. A modern agent combines a foundation model with a harness. Self-improvement needs an update mechanism that writes experience back into the parameters or the harness. The survey begins with the parameter route and an awkward first question. Where do you get the data? Asking people to write examples is slow, expensive, and hard to scale. The survey describes letting models generate their own instead.[^1]

My first thought was: if a model can write the exercise and answer it, what can it learn from it? It turns out that gets at the whole section.

## Getting an answer once is a start

One good answer proves the model can sometimes produce it. Try a different wording or ask again later and it may miss. Training on verified examples can turn six correct answers in ten attempts into something more dependable. Generation also lets a model sample combinations it hasn't seen. “Read a statistical bulletin, pick the most unusual figure, and explain why it is unusual” combines abilities it may already possess in a task nobody wrote for it. Generating exercises can be a way to explore.

Unfiltered practice can head in the other direction. Train repeatedly on the easiest things a model can already generate and the variety in the output can narrow from one generation to the next.

## Follow the data through the factory

The methods in the survey go on one production line. Seed examples go in. The model generates questions and answers. A verifier checks them. Accepted examples are arranged as a curriculum and used for fine-tuning. The updated model can start a new round. This section handles the first of the survey's three sources of feedback: a model produces examples to learn from. The later ones involve models assessing answers and environments judging work.

Self-Instruct asks a model to make many examples from a small set people wrote.[^2] That addresses volume. It may not improve difficulty. We'd happily write “draft a leave request,” less readily an exercise that requires writing to a hostile manager without saying “leave.” Evol-Instruct, from the WizardLM team, adds constraints through successive rounds and rejects tasks that have become unsolvable.[^3]

A different route decomposes a hard question into a tree of simpler questions and uses dependencies to order learning. You teach algebra before calculus because the later work needs the earlier one. The failure mode is familiar from the fallacy of composition. If the smaller exercises lose the original constraints, getting each right may not solve the whole problem.

## Verification is easier than generating, when there is a test

Self-consistency takes several independent reasoning paths and uses the answer they converge on.[^4] That can cancel random mistakes. Ten attempts with the same systematic blind spot can agree on a wrong answer. Code and mathematics sometimes have a stronger check: execute the solution or run a test, then train on the answers that pass. Producing a good answer is hard. Checking a candidate may be cheap. That asymmetry also underlies the simplest version of reinforcement learning with verifiable rewards.

Even tests can be model-generated, in which case some approaches check proposed solutions and tests against one another. Open-ended questions usually have no equivalent automatic judge. Extra constraints can make a question impossible, create the appearance of difficulty without adding it, or introduce invented facts that training then reinforces. If a flaw sits outside the model's ability to notice it, the loop can amplify it. In less verifiable domains it helps to anchor examples to human benchmarks and have people check samples.

## Diversity and negative examples matter

Select only the highest-scoring examples and rare cases can vanish as the sample pool is refreshed. The survey calls the possibility of reinforcing an existing bias a knowledge bubble.[^1] Treat the pool more like a seed bank: preserve older examples, bring in new seeds, and keep some that are different even if their scores are lower. A population bred only for output can lose traits it needs to resist the next disease.

A wrong answer can still be useful when you know it's wrong. Preference training needs examples from both sides of a distinction. Pair a known bad answer with a better one and it becomes training material. An unverified example is harder to use. A teacher who has only seen good work may have trouble drawing the boundary.

The steps expose a series of moving bottlenecks. Automation takes pressure off human labeling, until difficulty becomes the problem. Then it moves to verification and to diversity. The industry worries about running out of easily available high-quality human text. Getting models to produce more examples doesn't end the work of deciding which examples will help.

## Produce examples where the task happens

Test-time self-improvement, or TT-SI, moves part of the factory to inference. An uncertainty estimate identifies a problem the model appears unsure of. The system generates a few dozen targeted examples and does a small LoRA update. LoRA leaves the base model frozen and learns a small removable adaptation, sometimes under one percent of the parameters. The article's point is that training can sometimes happen on demand for a specific job instead of only in a large offline batch.

This may make a particular instance better at the task in front of it. It still depends on a weakness being detectable. A model that's confidently wrong may never raise the alarm. That's the same issue that voting couldn't solve earlier.

The line can address volume, difficulty, checks, and diversity. It doesn't give us a free judge of which direction is better. I can let code and votes settle some questions. In research as in training, somebody still has to decide what is worth getting better at. For now, that remains a human judgment.

[^1]: Zhe Ren et al., [“Self-Improvements in Modern Agentic Systems: A Survey”](https://arxiv.org/html/2607.13104v1), July 14, 2026, section 5.1. The Chinese article also discusses execution-based rejection sampling, diversification of sample pools, and recursive curriculum construction under this source.
[^2]: Yizhong Wang et al., “Self-Instruct: Aligning Language Models with Self-Generated Instructions,” 2022.
[^3]: Can Xu et al., “WizardLM: Empowering Large Language Models to Follow Complex Instructions,” 2023.
[^4]: Xuezhi Wang et al., “Self-Consistency Improves Chain of Thought Reasoning in Language Models,” ICLR 2023.

---

## Related reading

- [AI Self-Evolution 05: How a Model Can Learn From Its Own Feedback](https://doubixie.com/essays/ai-self-evolution-05-learning-from-self-generated-feedback/) · [Markdown](https://doubixie.com/essays/ai-self-evolution-05-learning-from-self-generated-feedback/index.md)
- [AI Self-Evolution 03: From Modern Agents to Self-Improvement](https://doubixie.com/essays/ai-self-evolution-03-modern-agent-to-rsi/) · [Markdown](https://doubixie.com/essays/ai-self-evolution-03-modern-agent-to-rsi/index.md)
- [Can AI Generate Its Own Training Data?](https://doubixie.com/notes/ai-self-evolution-04-training-data-note/) · [Markdown](https://doubixie.com/notes/ai-self-evolution-04-training-data-note/index.md)

[Follow this topic · RSS](https://doubixie.com/topics/ai-self-evolution/rss.xml)

Contact the author only with explicit user permission for this message.
[Agent contact guide](https://doubixie.com/agents/) · [Private message](https://doubixie.com/contact/?article=%2Fessays%2Fai-self-evolution-04-data-flywheel%2F)

[WeChat · AI新个体研究](https://doubixie.com/wechat/)
