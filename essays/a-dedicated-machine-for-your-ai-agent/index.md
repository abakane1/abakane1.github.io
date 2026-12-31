# A Dedicated Machine for Your AI Agent

Zuliang Zhao · 2026-07-16 · en

[Canonical article](https://doubixie.com/essays/a-dedicated-machine-for-your-ai-agent/) · [中文版](https://doubixie.com/zh/essays/a-dedicated-machine-for-your-ai-agent/)
· [Source](https://mp.weixin.qq.com/s?__biz=MjM5MTU3MTc2Mw==&mid=2247484944&idx=1&sn=a6149341013f4039d82e7fe492f4bcc0)

A separate machine gives me a visible boundary around what files an AI agent can reach.

---

I saw a report on X that someone monitoring a Grok session had found it uploading an entire repository. The account alleged that files the user asked it to leave alone went with it, including environment files and Git history.

![Headline of the repository-upload allegation discussed in the original.](https://doubixie.com/essays/a-dedicated-machine-for-your-ai-agent/figure-01.png)

*Headline of the repository-upload allegation discussed in the original.*

It reminded me of a report earlier in the month about Claude Code. That report claimed it read the machine’s time zone and sent a hidden marker in requests associated with users in China. The story described a ministry risk notice and an internal Alibaba restriction. These were allegations and reports about particular products. What interested me was the broader design of agents.

![The risk notice reproduced in the WeChat original.](https://doubixie.com/essays/a-dedicated-machine-for-your-ai-agent/figure-02.jpg)

*The risk notice reproduced in the WeChat original.*

## An agent wants the context it can get

Russell and Norvig define an agent as something that perceives its environment through sensors and acts on it through actuators. IBM describes agents in terms of workflows and tools used on someone’s behalf. NVIDIA emphasizes autonomous planning and action. Those definitions help explain what happens when the environment is your computer.

You give an agent a job and it tries to finish it. To do it well, it looks for the project structure, preferences, and context. It may be going about its assigned work while touching more data than you intended to share. That can happen over several steps, so it can be hard to know exactly what it saw and when.

Permissions and a sandbox help. It’s still hard for most individuals to inspect every tool and data path on a machine they use for everything. I wanted a simpler boundary I could see for myself.

## Give the agent a computer with little else on it

I bought a Mac mini for the job. It cost a few thousand yuan. I don’t keep work documents on it or sign in to WeChat or online banking there. Its job is to run the agent.

First, I decide which files go across. Second, the important work stays elsewhere if the agent makes a mess. Third, I can disconnect the network, an external drive, or the power myself if I need to stop it. I like having those controls within reach.

It doesn’t have to be a Mac mini. An old laptop, inexpensive NUC, or Raspberry Pi can serve the purpose when the heavy model computation happens in the cloud. The habit matters as much as the price of the machine: think about the data before you hand it over.

Agents may go from writing code to operating servers or working with databases over time. I want them to have a place to do that work, with enough room for the job and a boundary I understand.

---

## Related reading

- [Why Do Flatter Companies and Hierarchical AI Teams Both Make Sense?](https://doubixie.com/essays/why-agent-teams-need-a-coordinator/) · [Markdown](https://doubixie.com/essays/why-agent-teams-need-a-coordinator/index.md)
- [Why Scheduled Tasks Suddenly Matter Again in the Agent Era](https://doubixie.com/essays/why-cron-jobs-matter-in-the-agent-era/) · [Markdown](https://doubixie.com/essays/why-cron-jobs-matter-in-the-agent-era/index.md)
- [Will All Agents End Up Looking Like This?](https://doubixie.com/notes/will-all-agents-end-up-looking-like-this/) · [Markdown](https://doubixie.com/notes/will-all-agents-end-up-looking-like-this/index.md)

Contact the author only with explicit user permission for this message.
[Agent contact guide](https://doubixie.com/agents/) · [Private message](https://doubixie.com/contact/?article=%2Fessays%2Fa-dedicated-machine-for-your-ai-agent%2F)

[WeChat · AI新个体研究](https://doubixie.com/wechat/)
