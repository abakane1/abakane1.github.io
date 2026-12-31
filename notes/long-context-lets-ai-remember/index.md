# A Long Enough Context Lets an Agent Remember What It’s Doing

Zuliang Zhao · 2026-04-27 · en

[Canonical article](https://doubixie.com/notes/long-context-lets-ai-remember/) · [中文版](https://doubixie.com/zh/notes/long-context-lets-ai-remember/)
· [Source](https://mp.weixin.qq.com/s/1lPNDjv4D3RWNu0cdgwZOQ)

An experiment with DeepSeek’s one-million-token window and 300,000 Chinese characters of research notes.

---

If you use agents such as OpenClaw and Hermes for real work, you've probably watched one lose the thread around step seven or eight. It forgets what it's doing, repeats an operation, or goes round in circles.

Some of that is model capability. Much of it comes down to what the model can still see. On April 24, DeepSeek raised its context window to one million tokens. I tried it. It felt like a real step forward.

## Where did the first 30% go?

A 200,000-token window sounds generous. An agent can fill 20% to 30% of it before it has done much of anything. Behind the sentence you typed are system instructions, framework definitions, tool descriptions, and API documentation. Intermediate results pile up as the work proceeds and push earlier information out. Eventually the agent loses track of work it already did.

## What changes at one million tokens?

A million tokens can hold a long novel or twenty to thirty in-depth research reports. What I care about is how much of the problem the model can see at once.

A conventional knowledge base gives the model a few relevant passages to summarize. I fed DeepSeek more than 300,000 Chinese characters of research material and asked it to find the bottlenecks and contradictions. When I had fed it two or three documents at a time, it could tell me what each document said. This time it identified five key problems and connected evidence across files in ways I hadn't seen in the smaller batches.

## Drift is the problem

You can draw up a detailed plan, run every step, and still get the wrong result. By the end, the agent may have lost sight of what it set out to do. A larger window lets it keep the original goal and the judgments made along the way in view.

## The cost and the direction

Long contexts are slower and more expensive. At my rate of use, the allowance on Xiaomi's roughly 99–100 yuan plan with a 1M window lasts three or four days. With DeepSeek V4 Pro, I have gone from thinking about charges in hundredths of a yuan to tenths.

DeepSeek is open source, so I expect the capability to spread and prices to come down. Huawei also said that week that prices would fall in the second half of the year. What I want to see is how far we can get by giving the model enough room to work through the relationships itself. Some of the elaborate ways we split up work may turn out to be unnecessary.

---

## Related reading

- [Protect Your Curiosity in the AI Era](https://doubixie.com/notes/protect-your-curiosity-in-the-ai-era/) · [Markdown](https://doubixie.com/notes/protect-your-curiosity-in-the-ai-era/index.md)
- [One Year of OpenClaw](https://doubixie.com/notes/one-year-of-openclaw/) · [Markdown](https://doubixie.com/notes/one-year-of-openclaw/index.md)
- [The First Time I Considered Building My Own Agent Workbench](https://doubixie.com/notes/building-my-own-agent-workbench/) · [Markdown](https://doubixie.com/notes/building-my-own-agent-workbench/index.md)

Contact the author only with explicit user permission for this message.
[Agent contact guide](https://doubixie.com/agents/) · [Private message](https://doubixie.com/contact/?article=%2Fnotes%2Flong-context-lets-ai-remember%2F)

[WeChat · AI新个体研究](https://doubixie.com/wechat/)
