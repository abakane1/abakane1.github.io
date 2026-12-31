# AI Self-Evolution 06: Why Language Is a Key to Improvement

Zuliang Zhao · 2026-09-19 · en

[Canonical article](https://doubixie.com/essays/ai-self-evolution-06-language/) · [中文版](https://doubixie.com/zh/essays/ai-self-evolution-06-language/)
· [Source](https://mp.weixin.qq.com/s?__biz=MjM5MTU3MTc2Mw==&mid=2247485593&idx=1&sn=eac3dca5605098f33a8466923b1c0f19)
· [Topic guide](https://doubixie.com/topics/ai-self-evolution/)

Expressing an error and its cause in words gives the next attempt a more useful direction than a score alone.

---

The last installment was about how models can generate exercises, write answers, look for agreement across attempts, and train on the scores. The score leaves a question unanswered: if this attempt was bad, what exactly should change next time?

Natural-language feedback can carry a diagnosis and a proposed fix. A teacher writes comments as well as a grade. A model can now read the comments and try to act on them. That connects evaluation with revision.

## What a score leaves out

Ask AI to write a short financial analysis from supplied materials. It compares last year's full-year revenue with this year's first half and concludes that revenue has fallen sharply. One kind of feedback is 30 out of 100. The other is: you've compared different periods, so find last year's first-half figures and calculate the change again. If the material doesn't contain them, say a year-over-year comparison isn't possible yet.

The second response locates the problem, explains it, and offers a correction with a fallback if the evidence is missing. The survey calls this corrective feedback.[^1] Compressing a judgment into a score discards a lot of detail. Language can preserve some of it. “Do better” is also language, but is no more helpful unless it says what to do differently.

## Why the model can use the comment

A person reading about inconsistent reporting periods doesn't need a program to tell them what a full year is or why comparing periods requires data from the same part of the year. Pretraining gives a model language and task knowledge it can use in much the same way. “Compare the same periods” becomes a sequence of actions: check dates, locate comparable numbers, recalculate, revise the conclusion. The steps still need to be checked. The important development is that the feedback has a recipient capable of trying them.

On a complicated task I can often explain what's wrong without being able to write rules for all the cases or design a reward score that provides the right direction. A model can use the explanation directly. Another model can write it too. Give it the task, the materials, and the draft and ask it to find missing conditions, unsupported conclusions, or contradictions. Drafting, criticism, and revision can then pass information to one another in language.

## Carry the improvement into the next attempt

Fixing one answer doesn't mean the model will remember how to handle the same problem in another conversation. SELF connects language feedback to training. It first trains a model to give itself feedback and revise its work. Then the model drafts answers to instructions without reference answers, critiques them, and rewrites them. The revised answers are screened for fine-tuning, and the cycle can be repeated.[^2] Think of training on the corrected financial analysis. The criticism helped make a better example. The training objective, backpropagation, and parameter update are what change the model.

Reflexion takes a different route. An agent saves a textual reflection from a task in memory and retrieves it for a later attempt, without updating its weights.[^3] It might store “check reporting periods before comparing revenue.” Putting that back into context can prompt the next model call to check the dates. A parameter update and a memory update both have to solve the problem of keeping a useful lesson. Saying “I understand” in the current chat doesn't do it.

## Fluent criticism can be wrong

A model could miss the mismatched periods and ask for a stronger claim that revenue fell. Or it could notice the problem and add a sentence about standardizing periods without changing the numbers. The survey discusses plausible but incorrect critiques and superficial compliance.[^1] Fluent feedback can make a mistake sound better grounded than it is. If the model giving the criticism shares the authoring model's blind spot, another round of reflection won't automatically fix it.

I would check which table the figures came from, which period each covers, whether the calculation changed, and whether the conclusion goes beyond the material. Run tests where there are tests. Return to the data where there's source material. Criticism supplies something to try. Verification tells us whether to keep it.

The first part of this series considered how prior knowledge and language can narrow a search to meaningful next moves. Feedback supplies the other side. The survey describes natural language as a common medium for reasoning, execution, and modification.[^4] My reading is that one part of the process can use the information produced by another. A model can write, check, and revise. Several models can exchange instructions, criticisms, and reflections. People still supply goals and evidence and check the outcome. Models can carry some of the explaining and handoffs. When an agent can read what went wrong as a next action and keep the change that worked, it has a process it can repeat.

[^1]: Zhe Ren et al., [“Self-Improvements in Modern Agentic Systems: A Survey”](https://arxiv.org/html/2607.13104v1), July 14, 2026, section 5.2.
[^2]: Jianqiao Lu et al., [“SELF: Self-Evolution with Language Feedback”](https://arxiv.org/html/2310.00533v4), version 4, February 1, 2024, sections 3.1–3.2. The method first uses labeled examples to teach the relevant skills and mixes them into later training.
[^3]: Noah Shinn et al., [“Reflexion: Language Agents with Verbal Reinforcement Learning”](https://arxiv.org/html/2303.11366v4), version 4, October 10, 2023.
[^4]: Ren et al., [survey introduction](https://arxiv.org/html/2607.13104v1). The interpretation connecting both ends of the improvement process is the author's.

---

## Related reading

- [AI Self-Evolution 07: How AI Can Improve Its Own Prompts](https://doubixie.com/essays/ai-self-evolution-07-prompt-optimization/) · [Markdown](https://doubixie.com/essays/ai-self-evolution-07-prompt-optimization/index.md)
- [AI Self-Evolution 05: How a Model Can Learn From Its Own Feedback](https://doubixie.com/essays/ai-self-evolution-05-learning-from-self-generated-feedback/) · [Markdown](https://doubixie.com/essays/ai-self-evolution-05-learning-from-self-generated-feedback/index.md)
- [AI Keyboards Accidentally Closed an Old Snooping Loophole](https://doubixie.com/notes/keyboard-ai-changes-a-privacy-loophole/) · [Markdown](https://doubixie.com/notes/keyboard-ai-changes-a-privacy-loophole/index.md)

[Follow this topic · RSS](https://doubixie.com/topics/ai-self-evolution/rss.xml)

Contact the author only with explicit user permission for this message.
[Agent contact guide](https://doubixie.com/agents/) · [Private message](https://doubixie.com/contact/?article=%2Fessays%2Fai-self-evolution-06-language%2F)

[WeChat · AI新个体研究](https://doubixie.com/wechat/)
