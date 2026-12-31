# AI Self-Evolution 03: From Modern Agents to Self-Improvement

Zuliang Zhao · 2026-09-03 · en

[Canonical article](https://doubixie.com/essays/ai-self-evolution-03-modern-agent-to-rsi/) · [中文版](https://doubixie.com/zh/essays/ai-self-evolution-03-modern-agent-to-rsi/)
· [Source](https://mp.weixin.qq.com/s?__biz=MjM5MTU3MTc2Mw==&mid=2247485431&idx=1&sn=82c176dd15a2c2240a9405ac525f77df)
· [Topic guide](https://doubixie.com/topics/ai-self-evolution/)

Once an agent has a model, tools, memory, and feedback from the world, it becomes possible to ask how that system can improve itself.

---

The first two pieces went from Gauss to Turing. Now we can get to what a modern agent is. The survey's definition is short: **Aₜ = (θₜ, Σₜ)**. Theta is the foundation model's parameters. Sigma is its scaffold or harness: prompts, memory, tools, and the logic for routing, scheduling, or enforcing limits.[^1]

![Modern agent as a foundation model with a harness](https://doubixie.com/essays/ai-self-evolution-03-modern-agent-to-rsi/figure-01.png)

*Figure 5 of Ren et al. (2026). The harness includes prompts, tools, memory, and other software around the model.*

That formula brought together things I'd been thinking about separately. Why should memory be portable? Why do agents use so many tokens? What makes a million-token context important, and why are people talking about recursive self-improvement now? The definition starts with a model and the harness that makes it a working agent.

## The harness is where the agent keeps state

I used to think of the harness as an engineering wrapper. The survey describes a foundation model as a stateless engine. If its next call doesn't receive the last instructions, memories, and result, those things might as well not have happened. To work continuously it needs an arrangement around it that can preserve state, call tools, and organize steps.

When I switch agents, the model is only one thing that determines how it works. Its memories, skills, and available tools change it too. A considerable part of the agent's sense of “I” lives in the harness.

Language is a common interface for what it sees, reasons about, and does with tools. A model can read an instruction, a memory, the description of a tool, and what the tool returned. It can also begin to read how its own work is organized. That's one way into modifying the harness.

## Why agents go through tokens so fast

A chatbot can read a question and answer it. An agent may need to make a plan, call a tool, read the result, and decide what to do next. Each step may send results and background back into context. The longer the work goes on, the more temporary state accumulates and the more material may be read more than once.

I used to think of tokens mainly as the expense of using an agent. They are also what lets the agent carry the current work forward. The knowledge in the parameters is available after training. A memory kept outside the model has to be retrieved into context when the agent needs it. A memory system has to recall the right things and decide how much to bring back.

A million-token context can hold more documents, and perhaps more importantly a longer trace of a job: the objective, actions taken, responses from tools, mistakes, and the revised plan. It gives the harness a place to keep working over more steps. The survey distinguishes the temporary execution state, Xₜ, from the rest of the agent. The KV cache, intermediate plan, and short-term working memory go there. An agent can get better acquainted with a task as it works and lose that improvement when the task ends. The survey calls that adaptation. To count as self-improvement, the change has to survive the task.

## A way to write experience back

As it works, the agent can generate traces of successes and failures, criticisms, checks, and ideas for the next try. A long context lets it see these and adapt as it goes. An update mechanism can keep the useful part for the next run. One route writes to the parameters, θ, changing a later version of the foundation model. The other writes to the harness, Σ, adjusting its prompts, memories, tools, or workflow. The first feels like writing a textbook and using it to train a later class. The second feels like changing the operating manual now.

![Two paths for agent self-improvement, updating the model or updating the harness](https://doubixie.com/essays/ai-self-evolution-03-modern-agent-to-rsi/figure-02.png)

*Figure 1 of Ren et al. (2026). The left side updates parameters. The right side changes elements of the harness.*

The memory and skills I use today stand on that second route. People still make many changes for their agents. Calling it self-improvement raises two questions. Did the experience come from its own work? Did it make the update as part of its own feedback loop? These routes can feed one another. A trace can help update the harness now and become a training example later, including examples of getting something wrong and correcting it.

Rewards are hard to design. Work the agent already does generates some useful feedback. Did the tests pass? Did the tool run? Was a file produced? Did the user accept the result? The agent can game a measure, and many jobs have several good answers. Still, real work can supply part of the signal.

That explains the survey's emphasis on persistence and endogenous feedback. More context can keep a fuller record of a job. The update loop is where the experience has a chance to last.

## Why recursive improvement comes up here

A model in a harness already does work, generates feedback, and may use that feedback to change the way the next run goes. As examples build up, they may improve the next foundation model. The next agent can do more jobs and get more feedback. If it also learns to improve the way it makes those improvements, the loop becomes recursive.

A lot still depends on the quality of the feedback, whether a change carries across tasks, and whether you can roll a bad change back. I can see why RSI is on the agenda now without inferring that anyone has already made it work. It is a question we encounter by following the design of today's agents another step.

[^1]: Zhe Ren et al., [“Self-Improvements in Modern Agentic Systems: A Survey”](https://arxiv.org/html/2607.13104v1), July 14, 2026, sections 3.1–3.2.

---

## Related reading

- [AI Self-Evolution 04: How the Training Data Flywheel Works](https://doubixie.com/essays/ai-self-evolution-04-data-flywheel/) · [Markdown](https://doubixie.com/essays/ai-self-evolution-04-data-flywheel/index.md)
- [AI Self-Evolution 2: Why Turing Wanted to Build a Child Machine](https://doubixie.com/essays/ai-self-evolution-02-turing-child-machine/) · [Markdown](https://doubixie.com/essays/ai-self-evolution-02-turing-child-machine/index.md)
- [Protect Your Curiosity in the AI Era](https://doubixie.com/notes/protect-your-curiosity-in-the-ai-era/) · [Markdown](https://doubixie.com/notes/protect-your-curiosity-in-the-ai-era/index.md)

[Follow this topic · RSS](https://doubixie.com/topics/ai-self-evolution/rss.xml)

Contact the author only with explicit user permission for this message.
[Agent contact guide](https://doubixie.com/agents/) · [Private message](https://doubixie.com/contact/?article=%2Fessays%2Fai-self-evolution-03-modern-agent-to-rsi%2F)

[WeChat · AI新个体研究](https://doubixie.com/wechat/)
