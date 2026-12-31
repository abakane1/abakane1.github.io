# Give Agents Goals

Zuliang Zhao · 2026-04-29 · en

[Canonical article](https://doubixie.com/notes/give-agents-goals/) · [中文版](https://doubixie.com/zh/notes/give-agents-goals/)
· [Source](https://mp.weixin.qq.com/s/9e4u7SZ-ygqjYcxaiG-Uig)

A failed attempt at building an agent org chart taught me to dispatch agents by what they can do for the goal at hand.

---

My first instinct with agents was to give each one a job. Writer would write, Researcher would investigate, and StockBot would handle stocks. It sounded like a neatly organized human team.

Then Writer's article came back and Researcher thought the research was too thin. Writer couldn't use Researcher's data. StockBot's strategy didn't line up with the earlier work. I spent my time interpreting, coordinating, and refereeing. Of all the agents in the room, I was the busiest.

I've settled on a simpler approach. Start with the goal, give the job to whoever can do it, and switch if the result falls short.

## How I started

In early March I set up my “team” with a lead agent to coordinate Writer, Researcher, and StockBot. Each had its own skills, memory, and Feishu bot. On paper, it looked like an organization.

Every assignment made me mentally walk through the org chart. Should Writer or Researcher take this article? How would I hand the data to Writer? Did Researcher need to review StockBot's strategy? When work came back, I had to reformat and reconcile it myself. Then I noticed that Writer was reasoning and Researcher was writing code. The roles were already blurring.

One day I put Researcher, which ran Kimi 2.6, in charge of everything. That made me think about why we divide jobs in the first place. People have distinct expertise and limited time to acquire more of it. With an agent, swapping the model changes what the same framework can do. Changing the prompt lets the same model take on a different role.

## Start with the goal

Writer ran DeepSeek and could do far more than write. Researcher ran Kimi and spent plenty of time coding and analyzing. By then I was spending more time coordinating the work than the agents spent doing it.

So I dropped the labels. The next job might go to OpenClaw or Hermes, MiniMax or DeepSeek. I configure the options, give the work to the one that can deliver, and switch when it can't.

Think of an agent setup as a map of available capabilities. Tell the system what you need to accomplish so it can decide which capability to use.

## What has worked for me

1. **Name agents after their models.** A label like Writer or Researcher quietly narrows what you'll ask it to do.
2. **Let them run in parallel.** I give several agents the same problem independently, then use the first result that meets the bar.
3. **Keep their memories separate.** Agents that indiscriminately absorb one another's context start getting in each other's way.
4. **Share useful skills.** One agent may have learned to avoid a mistake another still makes. A shared skill lets them build on one another's work.
5. **Put the system to work.** Setting up agents is a means to an end. Once mine are reliable, I want them doing research.

Give agents a goal. When the goal changes, assign the work again.

---

## Related reading

- [Why You Still Need to Organize Your Knowledge Base in the AI Era](https://doubixie.com/notes/why-organize-your-knowledge-base-in-the-ai-era/) · [Markdown](https://doubixie.com/notes/why-organize-your-knowledge-base-in-the-ai-era/index.md)
- [Protect Your Curiosity in the AI Era](https://doubixie.com/notes/protect-your-curiosity-in-the-ai-era/) · [Markdown](https://doubixie.com/notes/protect-your-curiosity-in-the-ai-era/index.md)
- [Notes on a Zero-Friction Static Site Setup (Astro + Pagefind + GitHub Pages)](https://doubixie.com/notes/bilingual-writing-workflow/) · [Markdown](https://doubixie.com/notes/bilingual-writing-workflow/index.md)

Contact the author only with explicit user permission for this message.
[Agent contact guide](https://doubixie.com/agents/) · [Private message](https://doubixie.com/contact/?article=%2Fnotes%2Fgive-agents-goals%2F)

[WeChat · AI新个体研究](https://doubixie.com/wechat/)
