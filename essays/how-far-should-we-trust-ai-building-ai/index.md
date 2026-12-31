# When AI Builds AI, How Much of the Story Should I Believe?

Zuliang Zhao · 2026-06-09 · en

[Canonical article](https://doubixie.com/essays/how-far-should-we-trust-ai-building-ai/) · [中文版](https://doubixie.com/zh/essays/how-far-should-we-trust-ai-building-ai/)
· [Source](https://mp.weixin.qq.com/s?__biz=MjM5MTU3MTc2Mw==&mid=2247484371&idx=1&sn=4a3a3721c46fe7210f2b1f123073344a)
· [Topic guide](https://doubixie.com/topics/ai-self-evolution/)

Anthropic’s internal results are striking. They also leave questions about what engineering productivity measures and what it feels like to lose a familiar craft.

---

Anthropic had announced a confidential IPO filing on June 1. Three days later it published an account of AI helping build AI. The timing gave me a reason to ask how much weight to put on the figures, and the figures gave me a reason to keep reading.[^1]

By May 2026, Anthropic said that Claude was responsible for more than 80% of recently merged code, compared with a single-digit share early in 2025. Its engineers were shipping roughly eight times the historical baseline of code per engineer. In April, Claude helped deliver over 800 fixes and reduce an API error rate by about a factor of 1,000 in a particular class of cases. An engineer estimated that doing all the work by hand would have taken years. I take those as company measurements and estimates. The authors say plainly that lines of code are a poor stand-in for productivity and almost certainly overstate the gain.

I found that qualification important. Some evidence of coding capability can be checked against public benchmarks such as SWE-bench, though those cannot confirm a company's internal productivity. The account marks employee quotes as views expressed in internal discussion. It also cites METR on the gap between what developers think AI saved them and what a study can measure. None of that makes the company an independent witness. It does make the account more interesting than an unsupported growth pitch.

## Beyond producing code

The report shows open-ended investigations improving by roughly 50 percentage points over the period discussed. These are jobs such as working out why a model scored poorly, where even the engineer may start without a clear answer. Anthropic's research-judgment evaluation put Opus 4.5 at 51% in November 2025 and Mythos Preview at 64% in April 2026 against the human comparison. Those are scores on the company's task and evaluation, not a general judgment that AI makes better research decisions.

On a test that asked models to speed up code for training a small model while passing the same correctness checks, Mythos Preview reached about 52 times the starting speed. The account compared this with a fourfold improvement a skilled researcher might produce in four to eight hours. That contrast is about a specific task, not a general developer speedup. Anthropic also reported progress on code quality and said an automated reviewer caught about a third of a set of bugs linked to past incidents. The systems were beginning to do some of the checking as well as the writing.

## What it does to a craft

One employee described days when everything worked and it felt as if the tool could do their job better, then days when everything broke and they realized they no longer understood what it had been doing. That felt true to me. A motorcycle mechanic who can hear what's wrong has listened to thousands of engines. An engineer who can recognize a bad error has made and fixed many mistakes of their own. That skill is part of the person's sense of who they are. When a tool gets better at work you spent ten years learning, you have to look again at the relationship between your craft and your identity.

## How I read the warning

Anthropic describes several futures, including fully recursive self-improvement in which systems build their successors themselves. It also discusses an internationally coordinated slowdown and the possibility that an uncoordinated pause could leave more room for people who take less care. Those are possibilities and concerns, not a claim that the company has reached full recursion. I read them as people trying to describe something they increasingly see in their work, in language an outside audience can follow.

I'd pick one figure and try to check it, then try a small job myself. Which pieces of my work can a tool do now? Where does it still need me? Judging incomplete evidence is part of the work. You can spend half an hour with a model on a script, a page, or a short analysis and find out something you won't get from forwarding the article. I'm willing to take the measurements with some caution. I don't want to treat the possibility of change as beneath my attention.

[^1]: Anthropic Institute, [“When AI builds itself”](https://www.anthropic.com/institute/recursive-self-improvement). The results above are presented as the company's internal measurements, with the scopes and caveats described in the report.

---

## Related reading

- [AI Self-Evolution 07: How AI Can Improve Its Own Prompts](https://doubixie.com/essays/ai-self-evolution-07-prompt-optimization/) · [Markdown](https://doubixie.com/essays/ai-self-evolution-07-prompt-optimization/index.md)
- [AI Self-Evolution 05: How a Model Can Learn From Its Own Feedback](https://doubixie.com/essays/ai-self-evolution-05-learning-from-self-generated-feedback/) · [Markdown](https://doubixie.com/essays/ai-self-evolution-05-learning-from-self-generated-feedback/index.md)
- [Why Anthropic Would Turn Electricity From a Cost Into an Asset](https://doubixie.com/essays/anthropic-turns-power-into-an-asset/) · [Markdown](https://doubixie.com/essays/anthropic-turns-power-into-an-asset/index.md)

[Follow this topic · RSS](https://doubixie.com/topics/ai-self-evolution/rss.xml)

Contact the author only with explicit user permission for this message.
[Agent contact guide](https://doubixie.com/agents/) · [Private message](https://doubixie.com/contact/?article=%2Fessays%2Fhow-far-should-we-trust-ai-building-ai%2F)

[WeChat · AI新个体研究](https://doubixie.com/wechat/)
