# Token Factories Are Changing How We Count Productivity

Zuliang Zhao · 2026-05-15 · en

[Canonical article](https://doubixie.com/essays/token-factories-and-human-productivity/) · [中文版](https://doubixie.com/zh/essays/token-factories-and-human-productivity/)
· [Source](https://mp.weixin.qq.com/s?__biz=MjM5MTU3MTc2Mw==&mid=2247483993&idx=1&sn=8e33563516ccb1d4942452dd56719e9d)
· [Topic guide](https://doubixie.com/topics/token-economics/)

How to give agents a goal, budget their model calls, and judge the usefulness of what they deliver.

---

A token factory lets you buy the output of AI infrastructure through an API. You can use a model without renting the GPUs or operating the servers yourself. It’s like getting a power line to your desk. Now comes the question of how much you draw from it and what you get back.

## A different productivity measure

A familiar formula is output divided by people multiplied by time. For a ten-person team working eight hours, you count what it delivered and spread the result over those hours. That still tells you something. It leaves out a resource that can now account for much of the first pass.

A competitive analysis used to take two people two weeks. An agent team can put a first draft in front of one person in two hours. The quality still has to be assessed. Counting labor hours alone tells you little about the amount of model work or the judgment in the final analysis.

I’d try another measure alongside the old one: **useful output divided by the people involved and the tokens consumed.** How much did the model run cost, and how good was the resulting decision? One team might reach a better answer with a million tokens than another team does with ten million. A five-million-token overnight run is an expense if nobody can do anything with what it produced.

## Start with a goal and give it a budget

I prefer to give an agent team a result to reach. A title such as “researcher” or “writer” can describe a responsibility, but the work should start with the goal and what it will take to reach it efficiently.

Advertising offers a useful comparison. Marketers look at cost per click and ask whether the return justifies it. Suppose 800,000 tokens cost about RMB 30 and an analysis helps win a contract worth RMB 100,000. That’s over 3,000 times the model cost in potential contract value. The analysis is part of winning a contract, so the example is a way to compare scale rather than an attribution of the entire contract to model spend. A good-looking report that nobody can use may return close to zero on the same budget.

A team can define total spend, a ceiling for each task, and what sort of return would justify another run.

## Decide where the tokens should go

An agent may spend most of its budget on whatever part of the task it reaches first. I might allow 500,000 tokens for competitive research, 100,000 for analysis, and 50,000 for a clear report. That’s 650,000 in total. If the agent instead spends 800,000 drilling into details and leaves 50,000 to analyze them, it has worked hard and may still miss the point. Designing that division of work is part of managing an AI project.

A person’s contribution includes knowing how to use the output. Can you find the three conclusions that matter in a long report in five minutes? Can you define a task clearly enough to get a result in 50,000 tokens that would have taken 500,000 with a vague brief? Long texts and high usage can conceal the absence of a judgment just as easily as elaborate slides used to.

## A competitive analysis bill

In the old process, gathering information might take three days, organizing the data another two, and writing and revising a report another week. Three to five people might work on it over two weeks. The product manager puts in at least 20 hours. The direct labor cost is several thousand yuan. A misunderstood request or a gap in the evidence may only come to light at the end.

An agent can start with a specific goal: compare the pricing and feedback for competitors A, B, and C, supply evidence, and suggest actions. After about two hours it has a draft. The product manager spends 30 minutes checking it and gives the agent a narrower revision. One conclusion is too optimistic. One comparison is missing. A suggestion doesn’t fit the company’s resources. The final model run takes another few minutes.

In this illustration the product manager spends under an hour, tokens cost under RMB 100, and models plus direct human review come to less than RMB 200. The earlier process cost at least RMB 5,000 in labor. The advantage still depends on whether the manager’s judgment corrects what the model has missed.

I’ve seen the reverse. A vague goal can produce a run of five million tokens and a bill of several hundred yuan, along with a report no one can use. An unreviewed analysis can carry three-month-old data or conclusions irrelevant to the company. An agent accelerates the process you give it. A poor goal can lead it to a poor answer faster.

A token factory lowers the cost of getting started. It leaves the human jobs of setting a goal, judging the return, and deciding where the computation should go. I’d add one habit: know what you spent, what you got, and where the next run could be better.

## Data notes from the original

- China’s National Data Administration put average daily token calls at roughly 100 billion in early 2024, 100 trillion by the end of 2025, and more than 140 trillion in March 2026. Director Liu Liehong described the token as a unit of settlement for an intelligent economy.
- At GTC 2026, Jensen Huang described data centers as factories producing tokens.
- A May 2026 Goldman Sachs forecast put 2030 global token consumption at 24 times its 2026 level.
- The China Academy of Information and Communications Technology had started evaluating full-stack token factory services. The original also cited reports of cloud price increases up to 34 percent and a 15–30 percent month-on-month increase in H200 rental prices in February 2026.

---

## Related reading

- [Buying Tokens Is Easy. Measuring Results Is the Hard Part.](https://doubixie.com/essays/buying-tokens-is-easy-measuring-results-is-hard/) · [Markdown](https://doubixie.com/essays/buying-tokens-is-easy-measuring-results-is-hard/index.md)
- [Why Guangdong and Qinghai Both Put Token Factories in Their Computing Plans](https://doubixie.com/essays/guangdong-qinghai-token-factories/) · [Markdown](https://doubixie.com/essays/guangdong-qinghai-token-factories/index.md)
- [Why Tencent's Cross-Model Inference Release Matters for Token Factories](https://doubixie.com/notes/tencent-open-source-token-factory-signal/) · [Markdown](https://doubixie.com/notes/tencent-open-source-token-factory-signal/index.md)

[Follow this topic · RSS](https://doubixie.com/topics/token-economics/rss.xml)

Contact the author only with explicit user permission for this message.
[Agent contact guide](https://doubixie.com/agents/) · [Private message](https://doubixie.com/contact/?article=%2Fessays%2Ftoken-factories-and-human-productivity%2F)

[WeChat · AI新个体研究](https://doubixie.com/wechat/)
