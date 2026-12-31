# Four Ways to Choose an AI Agent

Zuliang Zhao · 2026-06-29 · en

[Canonical article](https://doubixie.com/essays/four-ways-to-choose-an-agent/) · [中文版](https://doubixie.com/zh/essays/four-ways-to-choose-an-agent/)
· [Source](https://mp.weixin.qq.com/s?__biz=MjM5MTU3MTc2Mw==&mid=2247484663&idx=1&sn=02a8e14c4ccb21650c546addfe6d873c)

Desktop assistants, configurable personal agents, coding tools, and a way to publish the work all fit different needs.

---

On June 16, Guangdong launched its province-level government AI platform, Wanqing. A government edition of WorkBuddy was announced alongside it, with access for civil servants across the province planned to follow. The proposed uses included drafting, checking documents, searching policy, answering operational questions, coordinating workflows, and helping people carry out tasks. The design included sandboxing, keeping data within the approved environment, compatibility with domestic infrastructure, and security audits.

![Wanqing’s announcement showing six planned government uses for WorkBuddy.](https://doubixie.com/essays/four-ways-to-choose-an-agent/figure-01.png)

*Wanqing’s announcement showing six planned government uses for WorkBuddy.*

What struck me was the change in who was expected to use an agent. The plans went beyond individual enthusiasts and a project in one office. But which of the many available products should a person try for their own work? Here’s how I thought about it in June.

## Start with a general desktop agent if a terminal puts you off

WorkBuddy and DingTalk’s Wukong can be installed as desktop applications and used after logging in. I would start with whichever set of services your work is already in.

![WorkBuddy’s main interface from the original post.](https://doubixie.com/essays/four-ways-to-choose-an-agent/figure-03.png)

*WorkBuddy’s main interface from the original post.*

In March, a measure cited in the original ranked WorkBuddy first among Chinese desktop AI-native office agents, with monthly visits several times the second-ranked product’s. Tencent released WorkBuddy Enterprise and AgentSuite on June 5. The regular edition offered models such as GLM-5.2, DeepSeek, Kimi, Hy3, and MiniMax without a separate key. It had more than 140 packaged specialist agents for work including marketing, finance, and commerce. A message from WeChat could also give the desktop agent a job while you were away. The free account then offered 2,500 credits.

![Model selection in WorkBuddy.](https://doubixie.com/essays/four-ways-to-choose-an-agent/figure-04.png)

*Model selection in WorkBuddy.*

![WorkBuddy’s collection of specialist agents.](https://doubixie.com/essays/four-ways-to-choose-an-agent/figure-05.png)

*WorkBuddy’s collection of specialist agents.*

Wukong, introduced by the DingTalk team in March 2026, was built around enterprise workflows in DingTalk, including approvals, meetings, projects, and documents. Kimi Work is another product in the same broad category. I found WorkBuddy easy to get into and stronger in packaged specialist agents and skills. If your work already lives in DingTalk, Wukong’s team integration may matter more.

![Wukong’s public product interface.](https://doubixie.com/essays/four-ways-to-choose-an-agent/figure-07.png)

*Wukong’s public product interface.*

## Try Hermes if you want more control

My OpenClaw installation was still on an April release and was doing what I needed. Starting afresh, I’d try Hermes. I found it fast and closer to a personal assistant, with memory that becomes more useful as it learns how you work.

The original setup ran the Hermes installer and then `hermes setup` to configure a model. The interesting part is what you can inspect afterward. Memory files govern what carries over, `AGENTS.md` describes behavior, skills specify workflows, and a persona file describes how the assistant presents itself. Reading those files taught me more about agents than many introductions.

I preferred a Mac mini if I was buying a dedicated machine. I’d use whatever budget remained for memory, since storage can be added later. I liked DeepSeek as an inexpensive model to try, even if it sometimes missed the point. At the time, RMB 50 went a long way for me. If setup feels like another project, an existing desktop agent can help you through it.

## Try ZCode or a coding agent if you want to build something

Coding with a model can be absorbing. It can get you most of the way quickly, and the remaining work keeps you engaged because you can see something you made taking shape. Claude Code and Codex were common choices. They could be installed from their npm packages, and tools such as CC Switch could help connect a different model provider.

ZCode was a desktop option. Zhipu released version 3.0 on June 15 with its own agent runtime and GLM-5.2 support. It’s worth trying if the terminal is the part that puts you off.

![ZCode interface as shown in the WeChat original.](https://doubixie.com/essays/four-ways-to-choose-an-agent/figure-16.png)

*ZCode interface as shown in the WeChat original.*

## Give people a way to see what you made

Desktop agents stop when the machine they’re using stops. There are two related problems for someone who wants to share research. First, make the result easy to present. Second, give the audience a link they can open whenever they want.

The open-source `guizang-ppt-skill` offered one way to turn an article, Markdown notes, or a talk outline into a single HTML file. It could make horizontal slide decks in an editorial magazine or Swiss-style data presentation layout. The repository reached 10,000 GitHub stars in 25 days, according to the original. I used it for a talk and liked how it projected.

![Example of a browser-based presentation produced with the guizang skill.](https://doubixie.com/essays/four-ways-to-choose-an-agent/figure-18.png)

*Example of a browser-based presentation produced with the guizang skill.*

A small virtual server can keep a research website available independently of your laptop. At the time, a basic one-core, two-gigabyte server under RMB 100 a year was enough for a small site. Tencent Cloud and Alibaba Cloud both offered options in that class. An agent can help work out what to put on the server and what it needs from you.

![Two examples of entry-level virtual server offers shown in the original.](https://doubixie.com/essays/four-ways-to-choose-an-agent/figure-20.png)

*Two examples of entry-level virtual server offers shown in the original.*

AI groups can spend all day comparing Opus 4.8 with GPT-5.5. Meanwhile offices are trying to fit assistants into everyday work. If I just want to start, I pick a desktop agent that works with the services I use. If I want control, I try Hermes. If I want to build, I open a coding tool. If I want other people to see what I made, I give it a page and a link.

- [WorkBuddy](https://workbuddy.cn/)
- [Hermes Agent](https://hermes-agent.org/)
- [ZCode](https://zcode-ai.com/)
- [guizang-ppt-skill](https://github.com/op7418/guizang-ppt-skill)

---

## Related reading

- [Why Do Flatter Companies and Hierarchical AI Teams Both Make Sense?](https://doubixie.com/essays/why-agent-teams-need-a-coordinator/) · [Markdown](https://doubixie.com/essays/why-agent-teams-need-a-coordinator/index.md)
- [Why You Still Need to Organize Your Knowledge Base in the AI Era](https://doubixie.com/notes/why-organize-your-knowledge-base-in-the-ai-era/) · [Markdown](https://doubixie.com/notes/why-organize-your-knowledge-base-in-the-ai-era/index.md)
- [Notes on a Zero-Friction Static Site Setup (Astro + Pagefind + GitHub Pages)](https://doubixie.com/notes/bilingual-writing-workflow/) · [Markdown](https://doubixie.com/notes/bilingual-writing-workflow/index.md)

Contact the author only with explicit user permission for this message.
[Agent contact guide](https://doubixie.com/agents/) · [Private message](https://doubixie.com/contact/?article=%2Fessays%2Ffour-ways-to-choose-an-agent%2F)

[WeChat · AI新个体研究](https://doubixie.com/wechat/)
