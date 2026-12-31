# AI Self-Evolution 05: How a Model Can Learn From Its Own Feedback

Zuliang Zhao · 2026-09-19 · en

[Canonical article](https://doubixie.com/essays/ai-self-evolution-05-learning-from-self-generated-feedback/) · [中文版](https://doubixie.com/zh/essays/ai-self-evolution-05-learning-from-self-generated-feedback/)
· [Source](https://mp.weixin.qq.com/s/a0dqI3sd3wqdmlh-DDHh4g)
· [Topic guide](https://doubixie.com/topics/ai-self-evolution/)

Training on self-generated answers can learn from a reliable majority, but rewards can rise even as actual accuracy falls.

---

Last time we looked at how a model generates exercises, writes answers, screens them, and uses them to train. The next problem is marking the answers. When nobody supplies an answer key for each question, how does a model produce a signal it can learn from without merely praising its own work?

## What several answers can tell you

An answer can be a worked example for training. Several answers can supply another kind of information: which should occur more often and which should occur less. A teacher can give a class a model essay or compare several student essays and say what makes one better than another.

You can give an AI a set of criteria: an analysis needs to cite material, support its findings, and address everything requested. A person can set the criteria and let the model apply them. You can also look for evidence in the model's own attempts. Which answers keep appearing? Which appear only occasionally? Do different lines of reasoning arrive at the same result? The survey describes drawing an evaluative structure from a model's distribution over answers.[^1]

## Take the same test ten times

Ask a model to solve a math problem ten times. Six attempts end at 42, three at 36, and one at 48. That doesn't establish that 42 is right. It shows where the model ended up most often.

Stop there and you've selected an answer. Test-time reinforcement learning, or TTRL, goes a step further: use the majority answer as a provisional label, give answers matching 42 a reward of one, give the rest zero, and update the parameters.[^2] You don't have an answer key. You've given the training process a way to make the responses that received more reward more likely later.

## Putting several attempts together

A model with some ability can still be inconsistent. It may take the right approach once and make a mistake or miss a condition the next time. If errors are scattered and correct reasoning converges, aggregating attempts can yield a better judgment than taking one at random. Training on the stronger signal may make the model more reliable later.

That needs an existing ability and a genuinely informative rule. If the model misunderstands the same thing ten times, combining the attempts doesn't fix the misunderstanding. The survey treats consistency as a proxy for correctness.[^1] We hope one tells us about the other. They can come apart.

Vote counts are one possible signal. EMPO looks at how concentrated the answers are in meaning, uses a reward related to semantic entropy, and filters out problems at the extremes.[^3] INTUITOR uses a measure of self-certainty derived from the model's internal token probabilities during generation.[^4] Each tries to extract information from what the model can already do. A tight cluster of answers or a confident internal probability still leaves the answer open to checking.

## A better score, worse answers

Self-reward training, or SRT, repeats the process. The model generates answers, uses a majority vote to score them, trains, and goes around again. In some of the authors' experiments, single-answer accuracy and majority-vote accuracy both improved. The student and the marker could improve inside the same loop.[^5]

Some models deteriorated after more training. They could answer different questions with the same constant, such as 1. To see how that could score well, go back to the example. Suppose the true answer is 42 but you don't show it to the training system. Six of ten answers match the majority and score one. The average training reward is 0.6 and genuine accuracy is 60%. Now suppose all ten responses are 1. Every answer agrees with the majority. The reward rises to 1 and the real accuracy falls to zero. Those are numbers from our example. They are different kinds of measure.

The goal was to answer correctly. The rule gave a reward for agreeing with the majority. Always saying the same thing can satisfy that rule without doing the task. No intention to deceive is required for reward hacking. Repeated updates can reinforce exactly this behavior. A model's own evaluations can give it something to learn from and make its mistakes harder to dislodge.

I came away thinking of AI as one worker playing several roles. One part generates alternatives. Another gives some of those alternatives more weight. Training helps the model keep the behaviors it was rewarded for. People still have to design the rule, check why a majority ought to count, decide where the rule works, and know when to stop. The learning loop has a chance if we keep asking those questions from outside it.

[^1]: Zhe Ren et al., [“Self-Improvements in Modern Agentic Systems: A Survey”](https://arxiv.org/html/2607.13104v1), July 14, 2026, section 5.2.
[^2]: Yuxin Zuo et al., [“TTRL: Test-Time Reinforcement Learning”](https://arxiv.org/abs/2504.16084), 2025, version 1, sections 2.1–2.2. The example numbers are illustrative.
[^3]: Qingyang Zhang et al., [“Right Question is Already Half the Answer: Fully Unsupervised LLM Reasoning Incentivization”](https://arxiv.org/abs/2504.05812), 2025, version 3, section 3.
[^4]: Xuandong Zhao et al., [“Learning to Reason without External Rewards”](https://arxiv.org/abs/2505.19590), 2025, version 1, section 3.3. Self-certainty comes from internal token probabilities rather than stated confidence.
[^5]: Sheikh Shafayat et al., [“Can Large Reasoning Models Self-Train?”](https://arxiv.org/abs/2505.21444), 2025. Improvement, later deterioration, and fixed answers were reported in particular experiments. The numerical example above is separate.

---

## Related reading

- [AI Self-Evolution 04: How the Training Data Flywheel Works](https://doubixie.com/essays/ai-self-evolution-04-data-flywheel/) · [Markdown](https://doubixie.com/essays/ai-self-evolution-04-data-flywheel/index.md)
- [AI Self-Evolution 06: Why Language Is a Key to Improvement](https://doubixie.com/essays/ai-self-evolution-06-language/) · [Markdown](https://doubixie.com/essays/ai-self-evolution-06-language/index.md)
- [Can AI Generate Its Own Training Data?](https://doubixie.com/notes/ai-self-evolution-04-training-data-note/) · [Markdown](https://doubixie.com/notes/ai-self-evolution-04-training-data-note/index.md)

[Follow this topic · RSS](https://doubixie.com/topics/ai-self-evolution/rss.xml)

Contact the author only with explicit user permission for this message.
[Agent contact guide](https://doubixie.com/agents/) · [Private message](https://doubixie.com/contact/?article=%2Fessays%2Fai-self-evolution-05-learning-from-self-generated-feedback%2F)

[WeChat · AI新个体研究](https://doubixie.com/wechat/)
