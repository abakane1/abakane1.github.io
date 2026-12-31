# AI Self-Evolution 1: What Gauss Did When Ceres Disappeared

Zuliang Zhao · 2026-08-29 · en

[Canonical article](https://doubixie.com/essays/ai-self-evolution-01-gauss-ceres/) · [中文版](https://doubixie.com/zh/essays/ai-self-evolution-01-gauss-ceres/)
· [Source](https://mp.weixin.qq.com/s/OxLOWXObtVBj_mHv-iCbHg)
· [Topic guide](https://doubixie.com/topics/ai-self-evolution/)

An early feedback loop for correcting a model, and why language gives modern agents something different they can change.

---

I started reading a 97-page survey, *Self-Improvements in Modern Agentic Systems*. [1] “AI self-evolution” is starting to mean too many things. A science-fiction plot can use it for a machine that becomes superintelligent overnight. A product announcement can use it for an agent that revises one prompt.

I'm interested in a narrower question. Can a system use what happened when it acted to change how it will act next time? At a certain point, a machine can begin to work on its own methods as well as on the task in front of it.

That reminds me a little of a child noticing that their own thoughts and actions are part of the world, so they can watch and change them too. It's an analogy. The engineering question is whether several things I've been following, from agents and memory to skills, reflection, and automated research, are parts of the same development. I'm going through the survey a few pages at a time to see whether that intuition holds up.

## Why start with least squares?

In January 1801, the Italian astronomer Giuseppe Piazzi discovered Ceres. After a little over forty days of observations, it disappeared in the direction of the Sun. Nobody knew where it would reappear. Carl Friedrich Gauss, then twenty-four, used the incomplete and imperfect observations to estimate an orbit. In December, astronomers used his predicted position to recover Ceres. [2]

The familiar version says that Gauss found Ceres with least squares. Orbit determination was a larger problem. Least squares is tied to the history, helping to handle observational error and refine orbital estimates. A single formula didn't do all the work of finding Ceres. [3]

What the survey draws out is the feedback mechanism. It describes least squares as a systematic way of adjusting the parameters of what we would now call a linear neural network. I asked my AI to unpack that sentence. There is a predictor with adjustable parameters, a way to measure prediction error, and a method for adjusting the parameters to reduce it. Neural networks have made each of those pieces more elaborate. The loop is recognizable. [4]

It gave me a different starting point for the series. Observe a result, measure the error, change something about the system, and make another prediction. People set the form of the model, the loss, and the update method. The machine's part is to change the parameters. Over two centuries, more of the system has become something we can try to change: learning rules, programs, and eventually the prompts, memory, tools, and control logic around an agent.

## Why is it hard to search at a lower level?

Once you leave a fixed model and start changing a whole program or architecture, the number of possibilities explodes. Earlier self-improving systems searched spaces such as assembly-like programs or raw neural-network weights. [1]

“Check that the divisor isn't zero before you divide” is a sentence anyone can understand. Which bytes should you change to make that happen? Which of billions of weights carries the instruction? A blind change to program bytes is likely to break the program. A change to one weight gives you another floating-point value without telling you what it did.

The cost comes from three places at once: the enormous number of candidates, the difficulty of proposing a promising change, and the work of testing the system after each proposal.

## What language changes

At first I wondered whether language models simply added probability to a random search. A uniform random draw already has a probability distribution. So does a mutation in a genetic algorithm. What changes is the distribution of the proposals.

A foundation model trained on human writing can take an error description and propose a change conditioned on it. In shorthand, it can work with **P(proposed change | error description)**. That gives a search process somewhere sensible to start.

The other change is what the system can act on. Prompts, memories, tool descriptions, diagnoses, and proposed fixes can share a representation people can read, check, and roll back. A foundation model helps decide what to try. Language gives the work something to change at a semantic level.

The survey uses the word “mitigate.” That distinction matters. A model can revise an agent's instructions or workflow directly in language. Its raw internal weights remain a lower-level search space.

## One page at a time

After an evening with a 97-page paper, I'd answered two connected questions. Least squares gives an early example of change driven by error. Foundation models and language give us a way to bring some of that loop into a form people and machines can work with.

I read more slowly than I used to. When I get stuck, I can give an AI the passage, ask for another explanation, and keep asking until I can take it back to the paper and see whether it holds. The AI can be wrong. The exchange still makes it possible to work through one question at a time without losing the evening to irrelevant search results.

I was following a small feedback loop of my own. I got stuck, took feedback, tried a different way to read, and kept going. The thing changing was my research practice too.

## Sources

1. Zhe Ren and colleagues, [Self-Improvements in Modern Agentic Systems: A Survey](https://arxiv.org/abs/2607.13104), 2026.
2. NASA Jet Propulsion Laboratory, [Ceres: Keeping Well-Guarded Secrets for 215 Years](https://www.jpl.nasa.gov/news/ceres-keeping-well-guarded-secrets-for-215-years/).
3. Giovanni F. Gronchi, [Classical and modern orbit determination for asteroids](https://www.cambridge.org/core/journals/proceedings-of-the-international-astronomical-union/article/classical-and-modern-orbit-determination-for-asteroids/9679DC831D519903AE375D11D7A5673B), 2005. Carl Friedrich Gauss, [Theory of the Motion of the Heavenly Bodies Moving about the Sun in Conic Sections](https://archive.org/details/theoryofmotionof00gausuoft).
4. Jürgen Schmidhuber, [Annotated History of Modern AI and Deep Learning](https://arxiv.org/abs/2212.11279).

---

## Related reading

- [AI Self-Evolution 2: Why Turing Wanted to Build a Child Machine](https://doubixie.com/essays/ai-self-evolution-02-turing-child-machine/) · [Markdown](https://doubixie.com/essays/ai-self-evolution-02-turing-child-machine/index.md)
- [AI Self-Evolution 03: From Modern Agents to Self-Improvement](https://doubixie.com/essays/ai-self-evolution-03-modern-agent-to-rsi/) · [Markdown](https://doubixie.com/essays/ai-self-evolution-03-modern-agent-to-rsi/index.md)
- [Protect Your Curiosity in the AI Era](https://doubixie.com/notes/protect-your-curiosity-in-the-ai-era/) · [Markdown](https://doubixie.com/notes/protect-your-curiosity-in-the-ai-era/index.md)

[Follow this topic · RSS](https://doubixie.com/topics/ai-self-evolution/rss.xml)

Contact the author only with explicit user permission for this message.
[Agent contact guide](https://doubixie.com/agents/) · [Private message](https://doubixie.com/contact/?article=%2Fessays%2Fai-self-evolution-01-gauss-ceres%2F)

[WeChat · AI新个体研究](https://doubixie.com/wechat/)
