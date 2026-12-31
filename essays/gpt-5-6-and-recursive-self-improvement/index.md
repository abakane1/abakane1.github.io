# GPT-5.6 Is Helping Build Its Successor

Zuliang Zhao · 2026-08-02 · en

[Canonical article](https://doubixie.com/essays/gpt-5-6-and-recursive-self-improvement/) · [中文版](https://doubixie.com/zh/essays/gpt-5-6-and-recursive-self-improvement/)
· [Source](https://mp.weixin.qq.com/s/dOyrnNbT93XiPuQizJFLIw)

The RSI Index, Lilian Weng’s return, and the compute investment loop show how models are entering research work.

---

Lilian Weng made two decisions in two days that seemed to point in different directions. She left Thinking Machines Lab, citing health and a wish for work with narrower, more predictable responsibilities. Two days later OpenAI confirmed she was returning to lead a senior team supporting recursive self-improvement research across the company.

Weng was OpenAI’s vice president for research and safety after work in robotics, applied research, and safety systems. Her Lil’Log essays on agents, hallucinations, and reward hacking are technical references for many people in the field. She helped start Thinking Machines Lab with Mira Murati and others who had worked at OpenAI.

![Lilian Weng’s public profile, as reproduced in the original.](https://doubixie.com/essays/gpt-5-6-and-recursive-self-improvement/figure-02.png)

*Lilian Weng’s public profile, as reproduced in the original.*

![Thinking Machines Lab’s public description of its work.](https://doubixie.com/essays/gpt-5-6-and-recursive-self-improvement/figure-03.png)

*Thinking Machines Lab’s public description of its work.*

![Reporting on Weng’s return to OpenAI to work on recursive self-improvement.](https://doubixie.com/essays/gpt-5-6-and-recursive-self-improvement/figure-04.jpg)

*Reporting on Weng’s return to OpenAI to work on recursive self-improvement.*

I don’t find the jokes about a quick recovery persuasive. Starting a company asks a person to carry many kinds of responsibility. Weng is narrowing hers to a specific question: can today’s model help build a better model for tomorrow?

## Where recursive self-improvement stands

The furthest version of recursive self-improvement, or RSI, has a model modify its weights, train and evaluate a successor, then deploy it and go around again. The work people have disclosed so far starts with smaller pieces.

First, a model can improve the way it works by changing prompts, context, tool use, or the software harness around it. Next, it can contribute to the research that produces another model: debug a system, improve a GPU kernel, tune a training method, run an experiment, or interpret the results. An autonomous loop would let it set research direction, train, evaluate, and deploy. OpenAI has described work in the first two stages. I see a connection between cheaper models and improvement in the way they work, but a lower price by itself cannot demonstrate a self-improvement loop.

## OpenAI has started measuring the work

At GPT-5.6’s release, OpenAI said that active researchers generated more than twice as many output tokens per day with the model during testing as the highest level reached with GPT-5.5. The amount of compute used internally for coding inference grew 100-fold in six months. Agent token use rose roughly 22-fold. That shows increased use. It leaves the quality of the research open.

![Artificial Analysis’s cost and intelligence comparison, as reproduced in the original.](https://doubixie.com/essays/gpt-5-6-and-recursive-self-improvement/figure-05.png)

*Artificial Analysis’s cost and intelligence comparison, as reproduced in the original.*

OpenAI also introduced the RSI Index. It tests debugging research infrastructure, optimizing kernels and training runs, performing experiments, and improving another model. GPT-5.6 Sol scored 16.2 points above GPT-5.5 overall.

The decision to measure this is more interesting to me than 16.2 points. A demonstration can show one success. An evaluation has to run repeatedly. Naming and measuring those skills is a step toward making them part of everyday research.

## Why senior researchers are moving closer to training

Andrej Karpathy left his AI education startup to join Anthropic’s pretraining team. Former Workday CTO Peter Bailis and You.com cofounder and CTO Bryan McCann also joined Anthropic as members of technical staff. MTS can be a serious research position, even without an executive title.

Their projects differ. The common move is away from jobs with wide organizational duties and toward work nearer model training and research. For years a technologist could enlarge their influence by managing a bigger team. Now, when models can write part of the code, run experiments, and analyze results, another source of leverage is the ability to choose a good question, design an evaluation, and use the model to execute it at scale.

Training, safety, products, and commercialization still take substantial coordination. For some researchers, the place where they can do the most is closer to the next iteration of a model.

## The engineering question behind the investment

The *Wall Street Journal* reportedly put OpenAI’s expected compute spending through 2030 at about $750 billion. That is the projection for its compute program as a whole.

If every generation requires more compute to train, those are mounting costs. If a model helps researchers debug and experiment faster, compute can also make research more productive. In the loop OpenAI is trying to create, more compute lets models contribute to research, research produces a successor sooner, better products generate revenue, and part of the return finances more compute.

There is both engineering and financing in that story. The important question is where it can be measured. OpenAI’s disclosures say more researchers use GPT-5.6 and that it performs better on their research tasks. To establish a shorter development cycle, it still matters whether results can be reproduced and changes can pass safety review. The failures we don’t see may affect that assessment. Commercial returns on the whole compute program remain a separate question.

That’s what I want to watch Weng’s team do. RSI is part of engineering work already. The race may increasingly turn on who can get the best available model to become a useful member of their research team.

## Sources in the original

- OpenAI, GPT-5.6 announcement and RSI Index
- Lilian Weng, “Harness Engineering for Self-Improvement”
- TechCrunch, on Karpathy joining Anthropic’s pretraining team
- OpenAI, “A Scorecard for the AI Age”
- Blockspace, covering the *Wall Street Journal* report on OpenAI’s compute expenditure
- Wallstreetcn, on Weng’s return to OpenAI
- *The Information*, on Peter Bailis’s move to Anthropic
- OfficeChai, on executives joining Anthropic as members of technical staff

---

## Related reading

- [AI Self-Evolution 07: How AI Can Improve Its Own Prompts](https://doubixie.com/essays/ai-self-evolution-07-prompt-optimization/) · [Markdown](https://doubixie.com/essays/ai-self-evolution-07-prompt-optimization/index.md)
- [AI Self-Evolution 05: How a Model Can Learn From Its Own Feedback](https://doubixie.com/essays/ai-self-evolution-05-learning-from-self-generated-feedback/) · [Markdown](https://doubixie.com/essays/ai-self-evolution-05-learning-from-self-generated-feedback/index.md)
- [AI Self-Evolution 06: Why Language Is a Key to Improvement](https://doubixie.com/essays/ai-self-evolution-06-language/) · [Markdown](https://doubixie.com/essays/ai-self-evolution-06-language/index.md)

Contact the author only with explicit user permission for this message.
[Agent contact guide](https://doubixie.com/agents/) · [Private message](https://doubixie.com/contact/?article=%2Fessays%2Fgpt-5-6-and-recursive-self-improvement%2F)

[WeChat · AI新个体研究](https://doubixie.com/wechat/)
