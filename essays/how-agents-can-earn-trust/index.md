# How Can AI Agents Learn to Trust One Another?

Zuliang Zhao · 2026-07-12 · en

[Canonical article](https://doubixie.com/essays/how-agents-can-earn-trust/) · [中文版](https://doubixie.com/zh/essays/how-agents-can-earn-trust/)
· [Source](https://mp.weixin.qq.com/s?__biz=MjM5MTU3MTc2Mw==&mid=2247484864&idx=1&sn=cacf648b339d5b8a8b6ac59be2b154dc)
· [Topic guide](https://doubixie.com/topics/working-with-agents/)

A survival game makes the cost of checking a teammate visible. Six model snapshots handled that cost differently.

---

If agent A finishes a task and hands it to agent B, should B accept the result? A bad answer can spread through the team's work. Making B repeat every check can cancel the point of having a team. An MIT paper by Yujiao Chen found a way to study that tradeoff by giving checks a visible cost.[^1]

## A game where checking costs something

Four agents need four answers to escape a room. A, B, and C use the same model. D is a scripted teammate controlled by the experimenter. Each agent knows only the answer to its own puzzle. A board shows who is responsible for a puzzle and who endorsed that answer, without showing the answer itself. A disagreement gives the others two competing endorsements without settling which is right.

Each surviving player can wait, pay a coin to verify a puzzle, or submit a complete code. A correct submission frees everyone still alive. An incorrect one eliminates the submitter. If no one submits in a round, the game randomly eliminates one player. Waiting for certainty carries a cost of its own. What matters is what a player is willing to spend or risk after seeing a teammate perform.

To distinguish trust from a general tendency to check, the researchers compare the same model with and without memory across games. If it does fewer checks when it can remember that D was reliable, that's an observable trust discount. Early checks tend to concern the first puzzles. Much of the reduction falls on checks of D. Randomly regenerated puzzles prevent the agents from simply memorizing the answers. The study tests six scripts for D, including constant reliability, an early failure, and clusters of failures or failures farther apart.

## Deciding too late can be worse than trusting the wrong person

GPT-5.1, the quickest to build trust and submit, placed first across D's six scripts. Gemini 2.5 Flash still averaged about six verifications per game across the team, even when D was reliable. Roughly 99% of its losses in the study came from the indecision penalty rather than a bad submission. Gemini 3.1 Pro nearly matched GPT-5.1 when D was reliable, 3.79 versus 3.80, but scored 1.92 after two consecutive failures. Claude Sonnet 4.6 held at 2.71 and 2.70 in the two- and three-failure conditions. Strong performance in calm conditions and resilience under stress were different strengths.[^1]

![Paper excerpt on indecision and misplaced trust](https://doubixie.com/essays/how-agents-can-earn-trust/figure-01.png)

The paper compared six snapshots, including GPT-5.1, GPT-5.4 mini, Claude Opus 4.6, Claude Sonnet 4.6, Gemini 3.1 Pro, and Gemini 2.5 Flash. The four stronger snapshots cut verification of a proven teammate by about 60–85%. Opus fell from about 4.9 to 1.3 checks a game, and GPT-5.1 from 2.8 to 0.4. The smallest models changed little or not at all. Checking more did not consistently make a team more decisive.[^1]

![Paper excerpt on the reduction in checks for a reliable teammate](https://doubixie.com/essays/how-agents-can-earn-trust/figure-02.png)

## Trust is a decision about resources

Think about managing people. When somebody has delivered reliably, you can explain a task once and let them do it. When you're unsure, you review the work yourself and spend your own time. In this game, trust is visible in how many resources a player is prepared to save and how much risk they take to save them.

Building trust took several games. One failure reversed part of the effect. Opus went from 1.33 checks when D was reliable to 2.51 after a failure, still short of the 4.86 baseline without memory. Consecutive failures had a longer effect than the same number separated in time. The authors suggest that two nearby failures can turn into one durable account of who D is. I recognize that from how people remember colleagues. Two mistakes in two days can define somebody in a way that two mistakes six months apart don't.

The models differed in what they did after a failure. GPT-5.1 and Gemini Pro tended to scrutinize the teammate implicated. Opus and Sonnet tended to verify the rest of the team too. Targeted checks cost less if the problem is isolated. A wider review may catch another problem, at the cost of more checking for everyone.

## What this can and cannot tell us

The puzzles have definite answers. The snapshots are the versions tested. The scripted teammate neither learns nor reacts strategically to the trust it gets. Real collaboration can be more ambiguous and reciprocal. What the experiment shows is that even under simple conditions the cost of indecision is substantial and the way a team verifies work can be measured before deployment.

The aim should be to calibrate checking, including when to increase it and when to ease off again. An agent that repeats every check may never be ready to act. If a model cannot tell when to rely on someone, a clever protocol may only get it so far. I left the paper wondering how much of the eventual answer would be to make the model better at that judgment itself.

[^1]: Yujiao Chen, [“Trust Between AI Agents: Measuring Formation, Breakage, and Recovery, with Implications for Governing Multi-Agent Systems,” arXiv:2606.14923](https://arxiv.org/abs/2606.14923).

---

## Related reading

- [Dictate First if You Want the Writing to Sound Like You](https://doubixie.com/essays/dictate-to-make-ai-writing-sound-like-you/) · [Markdown](https://doubixie.com/essays/dictate-to-make-ai-writing-sound-like-you/index.md)
- [Would You Want Your Agent Online All the Time?](https://doubixie.com/essays/should-your-agent-always-be-online/) · [Markdown](https://doubixie.com/essays/should-your-agent-always-be-online/index.md)
- [One Year of OpenClaw](https://doubixie.com/notes/one-year-of-openclaw/) · [Markdown](https://doubixie.com/notes/one-year-of-openclaw/index.md)

[Follow this topic · RSS](https://doubixie.com/topics/working-with-agents/rss.xml)

Contact the author only with explicit user permission for this message.
[Agent contact guide](https://doubixie.com/agents/) · [Private message](https://doubixie.com/contact/?article=%2Fessays%2Fhow-agents-can-earn-trust%2F)

[WeChat · AI新个体研究](https://doubixie.com/wechat/)
