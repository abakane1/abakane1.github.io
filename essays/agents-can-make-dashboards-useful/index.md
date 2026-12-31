# What Agents Can Do for Dashboards

Zuliang Zhao · 2026-07-19 · en

[Canonical article](https://doubixie.com/essays/agents-can-make-dashboards-useful/) · [中文版](https://doubixie.com/zh/essays/agents-can-make-dashboards-useful/)
· [Source](https://mp.weixin.qq.com/s?__biz=MjM5MTU3MTc2Mw==&mid=2247484957&idx=1&sn=a2a83dbaff1401beadf8d4251f4c14be)
· [Topic guide](https://doubixie.com/topics/ai-devices/)

Agent-generated interfaces can refresh data, answer a question in context, and make the results visible while the work runs.

---

I’ve been watching agent demos. A colleague looked at them and asked, “Aren’t these all dashboards?” The more I thought about it, the more sense it made.

In May, Anthropic engineer Thariq Shihipar wrote about [the surprising effectiveness of HTML](https://thariqs.github.io/html-effectiveness). I first took it for another argument about whether AI should output HTML or Markdown. Now I think he was building dashboards without calling them that. Agents give us a way to bring many dashboards that hardly get used back to life.

![A Chinese write-up of Thariq Shihipar’s examples of using HTML with Claude Code.](https://doubixie.com/essays/agents-can-make-dashboards-useful/figure-01.png)

*A Chinese write-up of Thariq Shihipar’s examples of using HTML with Claude Code.*

## What went wrong with dashboards?

A pilot takes in altitude, speed, heading, and fuel in a glance. A good dashboard compresses information, shows it at several levels, and lets someone change perspective quickly. That’s useful for researchers, investors, and managers facing more data than they can read in sequence. When I read a paper, I sometimes prefer a one-page agent briefing. Or I print the whole thing and spread the pages across the floor so I can scan back and forth.

![The original’s illustration of reading several printed pages side by side.](https://doubixie.com/essays/agents-can-make-dashboards-useful/figure-02.jpg)

*The original’s illustration of reading several printed pages side by side.*

Why don’t more business dashboards work like that? One account citing Gartner says 58 percent of business decision-makers choose to rely on intuition rather than the numbers on the dashboard. BI practitioners have described elaborate systems that end up as showpieces. I think three things go wrong.

1. **The page cannot change with the work.** An edit can require requirements review, a warehouse slot, data engineering, testing, and deployment. By then the way people do the work may have changed again.
2. **The data falls behind.** Integrating data, maintaining interfaces, and settling responsibility between departments take steady effort. Stale data quickly makes the dashboard unhelpful.
3. **Looking at it doesn’t improve a decision.** Each graphic needs thought about what it is supposed to help someone decide. Polished but unconsidered charts fill the screen before that question is answered.

Tableau Next’s move toward agent-driven BI suggests the people building these platforms have seen the same problem.

## A dashboard can be made for the task in front of you

Shihipar describes code reviews where an interactive HTML panel puts the diff on one side and categorized findings on the other, with colors for severity. Plans become foldable documents with charts, timelines, and cards for owners. A design system can be shared as a single HTML file. He says 99 percent of his tokens went into interfaces people would want to look at and 1 percent went into production code. It’s worth spending time making the work visible before making changes you cannot see clearly.

I think the important shift is that the dashboard can be temporary. Traditionally it was like building a house, with a foundation and a floor plan that would be expensive to change. An agent can put up a tent as a task comes in, take it down afterward, and put up a different one for the next job. Each of the 20 examples in Shihipar’s article starts with a task and generates a usable browser interface for it.

## What makes it useful?

First, people need to be able to interact. An agent can connect data, render the screen, and pull information together. People still choose where to go and when to stop. If all they do is look, the agent can only guess what they need.

Second, the data should stay fresh. The agent can collect it on a schedule and apply reusable chart templates. A request to change a chart can get a visible response without waiting for a development cycle.

Third, speed matters. Thirty seconds of an empty screen makes it hard to stay engaged. Show the structure first, then the trend, then the detail. Let the user see the answer taking shape.

Finally, interface design matters more as the data and interaction get faster. A manager’s time on the page should go toward making a judgment. A screen people can understand at a glance serves that purpose better than one that takes training to read.

Traditional systems made individual customization expensive. An agent can generate a view close to the moment a decision needs it. That’s the part of the dashboard idea I’m most interested in seeing work.

## Sources

- [Thariq Shihipar’s article and examples](https://thariqs.github.io/html-effectiveness)
- [Lenny’s Newsletter interview on HTML and agent output](https://www.lennysnewsletter.com/p/how-i-ai-html-is-the-new-markdown)
- [Gartner finding as reported by Esensoft](https://www.esensoft.com/industry-news/dx-55272.html)
- [BI practitioner discussion](https://zhuanlan.zhihu.com/p/666075699)

---

## Related reading

- [AI Form Factors 07: Does Your Home Need an AI Supercomputer?](https://doubixie.com/essays/ai-form-factors-07-does-your-home-need-an-ai-supercomputer/) · [Markdown](https://doubixie.com/essays/ai-form-factors-07-does-your-home-need-an-ai-supercomputer/index.md)
- [AI Form Factors 6: How Stories Make Us Try AI](https://doubixie.com/essays/ai-form-factors-06-how-stories-make-us-try-ai/) · [Markdown](https://doubixie.com/essays/ai-form-factors-06-how-stories-make-us-try-ai/index.md)
- [Why Do Flatter Companies and Hierarchical AI Teams Both Make Sense?](https://doubixie.com/essays/why-agent-teams-need-a-coordinator/) · [Markdown](https://doubixie.com/essays/why-agent-teams-need-a-coordinator/index.md)

[Follow this topic · RSS](https://doubixie.com/topics/ai-devices/rss.xml)

Contact the author only with explicit user permission for this message.
[Agent contact guide](https://doubixie.com/agents/) · [Private message](https://doubixie.com/contact/?article=%2Fessays%2Fagents-can-make-dashboards-useful%2F)

[WeChat · AI新个体研究](https://doubixie.com/wechat/)
