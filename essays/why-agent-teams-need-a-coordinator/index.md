# Why Do Flatter Companies and Hierarchical AI Teams Both Make Sense?

Zuliang Zhao · 2026-12-13 · en

[Canonical article](https://doubixie.com/essays/why-agent-teams-need-a-coordinator/) · [中文版](https://doubixie.com/zh/essays/why-agent-teams-need-a-coordinator/)
· [Source](https://mp.weixin.qq.com/s/WR181P66RA3LCmj2vEBjcD3UFFG8KPFpoCH43HKAEEG5P3Ve1KWD3qD3w3QD0X7Dll4InF6B41m)
· [Topic guide](https://doubixie.com/topics/working-with-agents/)

After juggling a dozen agent conversations, I found a better job for a lead assistant. It can handle the handoffs while I keep the decisions that require judgment.

---

I've been trying out Google's `/swarm` mode. On November 10, 2026, Google announced a preview in Antigravity alongside Gemini 4 Carbon. [1]

In version 2.37, which Google Cloud developer advocate Kaz Sato tested, you can watch the work unfold in Hive View. A coordinator occupies the hexagon in the middle. Each surrounding cell holds a worker and turns green when that worker finishes. [2]

![Hive View in Antigravity 2.37](https://doubixie.com/essays/why-agent-teams-need-a-coordinator/figure-01.png)

*Figure 1. Hive View in Antigravity 2.37. Detail from Kaz Sato's demonstration, Google Cloud – Community, December 3, 2026.*

Here's what that looks like in practice. I give one instruction. The main conversation takes on the job of coordinator. It divides the work and draws a line around the files each worker can touch, leaving the actual coding to them.

Named workers such as `@parser`, `@api-tests` and `@docs` get to work. They can share the main session's model and working directory, or the coordinator can assign different models by role. Carbon, for instance, can handle planning and a critical review while lighter models implement the changes in parallel. [1]

Typically, there's a `@verifier` for every two to four workers to run tests and challenge the changes. A `@monitor` watches for stalls. Agents post assignments, questions and results on a common board. They can't message each other privately, and sleeping agents use no tokens. [2]

Looking at that honeycomb alongside *NatureSwarm*, a 92-page preprint posted to arXiv on December 3, I was struck by something. [3]

Google calls it a swarm and draws it as a hive. Yet the division of labor is unmistakably hierarchical. A human sets the goal, a coordinator breaks it down, workers tackle pieces in parallel, and dedicated reviewers check the results.

After a fair amount of trial and error in my own research and editing, I've settled on much the same arrangement. I use one conversation to settle the question, send other agents off to investigate and check sources independently, and make the final call myself.

That leaves me with a puzzle. Companies are cutting layers of middle management. Why do I seem to get better results when I put a layer back between myself and my agents?

---

Start with the problem a flatter organization is trying to solve.

There's a limit to how many demanding lines of work one person can follow for long. That's why large organizations built pyramids of reporting relationships in the first place. But each handoff also brings the interests of another person into play.

A manager has a position to defend. Nobody likes being sidelined. We want to show we contribute, avoid being blamed and leave ourselves a little room when we report upward. Those are ordinary human impulses. Each additional layer filters the information one more time and slows a decision a little further.

Gallup's January 2026 US workplace research puts the average number of direct reports at 12.1, up from 10.9. The median stayed around five or six. [4] Amazon asked its organizations to raise the ratio of individual contributors to managers by at least 15% to move decisions closer to the work. [5] Meta wanted fewer layers, while generally preferring managers to have no more than ten direct reports. [6]

Companies still need somebody to manage the work. What wears people down is the effort of getting a message through all those layers and the jockeying for position along the way.

![Direct reports per US manager](https://doubixie.com/essays/why-agent-teams-need-a-coordinator/figure-02.png)

*Figure 2. Direct reports per US manager. Two enlarged excerpts from Jim Harter's Gallup article, January 13, 2026.*

An AI assistant changes one premise. It has no career to protect. It doesn't care who gets the credit or need to add an approval step to prove that its job matters.

When everyone is focused on completing the assignment, communication can get very cheap. Set out the task and the boundaries, and an agent gets on with it. Two agents can hand work back and forth in structured messages, code diffs and checklists. There's very little small talk, feeling each other out or passing the buck.

Take away much of that social overhead and a hierarchy begins to look surprisingly lightweight.

![The different kinds of friction each structure addresses](https://doubixie.com/essays/why-agent-teams-need-a-coordinator/figure-03.png)

*Figure 3. The different kinds of friction each structure addresses. Diagram by the author.*

---

If communication is so cheap, couldn't I simply work with every agent directly?

Try it. With a dozen conversations going, I spend my day switching contexts, checking progress and repeating assumptions I thought I'd already explained. I wanted help with my work. Instead, I've taken a full-time job carrying messages between windows.

What if I step away and let the agents sort it out as equals?

In January 2026, Cursor engineer Wilson Lin described an early setup in which peers claimed tasks in a shared file and locked it to make updates. Sometimes the lock stayed held too long or someone forgot to release it. Even when locking worked, the team reported that 20 concurrent agents did about as much work as two or three. Optimistic concurrency introduced a different problem. Agents gravitated toward small, safe edits and left the hard problems alone. After introducing distinct planners, workers and judges, the team reported running hundreds of workers concurrently during a browser-building experiment that lasted nearly a week. [7]

The *NatureSwarm* researchers put a price on one big group chat. With 1,024 simulated drones using Gemini 2.5 Flash-Lite, letting everyone post to and read the entire board cost $37.62 per episode and produced a 70.8% rescue rate, averaged across two simulated worlds. With communication confined to local interactions, the cost fell to $1.94 and the rescue rate rose to 81.4%. The open board cost about 19 times as much. [3]

![How Cursor divided the work among planners, workers and judges](https://doubixie.com/essays/why-agent-teams-need-a-coordinator/figure-04.png)

*Figure 4. How Cursor divided the work among planners, workers and judges. Enlarged excerpt from Wilson Lin's account, January 14, 2026.*

![Results for 1,024 simulated drones using Gemini 2.5 Flash-Lite](https://doubixie.com/essays/why-agent-teams-need-a-coordinator/figure-05.png)

*Figure 5. Results for 1,024 simulated drones using Gemini 2.5 Flash-Lite. Averages across two worlds, with costs at listed API prices per episode. NatureSwarm, Figure 2f, p. 5, and Supplementary Note 14, p. 57.*

That's why I keep coming back to the idea of a lead assistant. I want one agent in front of me to break up the job, assign work and challenge the results. I want to be involved at the points where my judgment counts.

[Why scheduled tasks matter in the age of agents](https://doubixie.com/essays/why-cron-jobs-matter-in-the-agent-era/)

Two choices make a difference here.

First, give the coordinator a strong model. Over time I've found that models have different temperaments. Some are good at thinking through a design and finding holes in it. Others are quick and inexpensive enough to run many tasks at once. Pairing them is half the fun. Google's `/swarm` lets you reserve Carbon for coordination and review and use lighter models for implementation. [1]

In one *NatureSwarm* evolutionary simulation with 16 drones, the population using the stronger Gemini 4 Argon retained a central coordinator. A separate test with 64 drones required help across regions. With communications intact, a planner-assisted coordinator rescued 79.1% of those in need, versus 73.3% under purely local coordination. Silence the base station, though, and those numbers became 56.5% and 72.5%, respectively. [3]

![Cross-region coordination with 64 drones](https://doubixie.com/essays/why-agent-teams-need-a-coordinator/figure-06.png)

*Figure 6. Cross-region coordination with 64 drones. Averages over 32 episodes using Gemini 2.5 and 3.1 Flash-Lite. NatureSwarm, Supplementary Note 10, p. 51.*

Second, keep the decisions only a person can make. Come up with the idea, choose the goal, weigh trade-offs, set limits and sign off. GitHub's rules for Copilot cloud agent spell out one way to do it. The agent can open a draft pull request. It can't mark it ready for review, approve it or merge it. A human has to review and merge the change. [8]

![GitHub's rules for reviewing, approving and merging a Copilot cloud agent draft pull request](https://doubixie.com/essays/why-agent-teams-need-a-coordinator/figure-07.png)

*Figure 7. GitHub's rules for reviewing, approving and merging a Copilot cloud agent draft pull request. Enlarged excerpt from GitHub Docs, checked December 8, 2026.*

---

The two trends now make sense to me. Flatter companies aim to reduce the friction that comes with rank. Agents bring much less of that friction to a hierarchy, while my own attention remains as scarce as ever. A capable assistant can coordinate the work and filter what needs my attention.

I can leave the group chat and the micromanagement behind and concentrate on the few decisions that matter.

[Spark a question, widen the horizon, make the call](https://doubixie.com/notes/human-ai-collaboration-spark-horizon-decision/)

Which raises the next question. How many agents can one person manage? How many workers can one coordinator handle before the hierarchy itself hits a ceiling?

I'll save that for another essay.

## Related essays

[Give agents goals](https://doubixie.com/notes/give-agents-goals/) · [The fallacy of composition](https://doubixie.com/essays/agents-fallacy-of-composition/) · [Should your agent always be online?](https://doubixie.com/essays/should-your-agent-always-be-online/)

## Sources

1. Google Antigravity, Gemini 4 Carbon and /swarm, November 10, 2026 <https://antigravity.google/blog/gemini-4-carbon-in-google-antigravity/>
2. Kaz Sato, Agent swarm development with Antigravity, Part 1, Google Cloud – Community, December 3, 2026 <https://medium.com/google-cloud/agent-swarm-development-with-antigravity-part-1-why-swarms-and-what-swarm-offers-966c7c860777>
3. Kunlun Zhu et al., NatureSwarm, arXiv preprint, December 3, 2026 <https://arxiv.org/abs/2612.06455>
4. Jim Harter, Gallup, Span of Control, January 13, 2026 <https://www.gallup.com/workplace/700718/span-control-optimal-team-size.aspx>
5. Andy Jassy, Amazon, Strengthening our culture and teams, September 16, 2024 <https://www.aboutamazon.com/news/company-news/ceo-andy-jassy-latest-update-on-amazon-return-to-office-manager-team-ratio>
6. Mark Zuckerberg, Meta, Update on the Year of Efficiency, March 14, 2023 <https://about.fb.com/news/2023/03/mark-zuckerberg-meta-year-of-efficiency/>
7. Wilson Lin, Cursor, Scaling long-running autonomous coding, January 14, 2026 <https://cursor.com/blog/scaling-agents>
8. GitHub Docs, Risks and mitigations for GitHub Copilot cloud agent, accessed December 8, 2026 <https://docs.github.com/en/copilot/concepts/security-governance-and-network-settings/risks-and-mitigations>

---

## Related reading

- [Why Scheduled Tasks Suddenly Matter Again in the Agent Era](https://doubixie.com/essays/why-cron-jobs-matter-in-the-agent-era/) · [Markdown](https://doubixie.com/essays/why-cron-jobs-matter-in-the-agent-era/index.md)
- [Spark a Question, Widen the Horizon, Make the Call](https://doubixie.com/notes/human-ai-collaboration-spark-horizon-decision/) · [Markdown](https://doubixie.com/notes/human-ai-collaboration-spark-horizon-decision/index.md)
- [After the AI Reorg, How Much Time Will Big Tech Give Its Engineers?](https://doubixie.com/essays/how-much-time-will-big-tech-give-ai/) · [Markdown](https://doubixie.com/essays/how-much-time-will-big-tech-give-ai/index.md)

[Follow this topic · RSS](https://doubixie.com/topics/working-with-agents/rss.xml)

Contact the author only with explicit user permission for this message.
[Agent contact guide](https://doubixie.com/agents/) · [Private message](https://doubixie.com/contact/?article=%2Fessays%2Fwhy-agent-teams-need-a-coordinator%2F)

[WeChat · AI新个体研究](https://doubixie.com/wechat/)
