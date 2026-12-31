# Reading the 2026 AI Economy Report, Part III: Tokens and Revenue

Zuliang Zhao · 2026-07-03 · en

[Canonical article](https://doubixie.com/essays/reading-the-2026-ai-economy-report-part-three/) · [中文版](https://doubixie.com/zh/essays/reading-the-2026-ai-economy-report-part-three/)
· [Source](https://mp.weixin.qq.com/s?__biz=MjM5MTU3MTc2Mw==&mid=2247484712&idx=1&sn=3c2abf7069c12b5c28a7f9bef53e0c95)
· [Topic guide](https://doubixie.com/topics/token-economics/)

Metered AI usage connects costs to projects. Exponential View’s report asks how to measure the value that comes out.

---

This is the last of three pieces on Exponential View's *State of the AI Economy 2026*. The revenue analysis excludes China. The report's global token-volume chart includes it.[^1] Both measures help answer different questions about the economics of AI.

## What the industry can count

The report estimates worldwide inference use at over 30 quadrillion tokens a month, 14 times the level a year earlier. Volume is measured less precisely than revenue because providers count and report tokens differently. Even so, the order of magnitude gives an idea of how fast usage was growing.

![Estimated monthly global inference tokens and year-on-year growth](https://doubixie.com/essays/reading-the-2026-ai-economy-report-part-three/figure-01.png)

Lower prices appear to bring even more use. Exponential View compares a 90% fall in price and a large rise in usage at OpenAI, a 97% price fall and 50-fold increase in volume at Google, and a 50% price fall and twelvefold increase at ByteDance. It estimates elasticities of about 1.2–1.8 across providers, implying 12–18% more tokens for a 10% lower price. Under those relationships, total spending can rise. Since prices and usage both change over time, the report cautions that the comparison can overstate the price effect itself.

![Price declines, increased usage, and the report’s elasticity estimate](https://doubixie.com/essays/reading-the-2026-ai-economy-report-part-three/figure-02.png)

It reminds me of earlier work on demand for tokens outside China. Better efficiency can make more uses affordable and consumption can increase. Sam Altman similarly argued that the price of a given level of AI falls about tenfold a year and that lower prices bring more use.

## Measuring the bill is a start

The report compares token pricing with pay-per-click advertising. Google AdWords adopted cost-per-click pricing in 2002. Paying for a measurable action tied advertising expense to where it was used and what return it might generate. A large advertising market eventually grew around that capability. Metered AI lets a company ask how much of its spend came from a given project and assess what time or work the project saved.

![Exponential View’s comparison with the introduction of pay-per-click advertising](https://doubixie.com/essays/reading-the-2026-ai-economy-report-part-three/figure-03.png)

We are still missing a dependable measure of the value we got. A thousand tokens might solve a mathematics problem or produce a useless answer. They can cost the same. Other technologies went from counting what was easy to count to tracking usage that mattered: from lamps to kilowatt-hours, page views to clicks or acquisitions, and megabytes to engagement. Intelligence is the proposed value here. Counting tokens only gets so far.

![How billing measures and value measures differ across technology waves](https://doubixie.com/essays/reading-the-2026-ai-economy-report-part-three/figure-04.png)

The authors propose multiplying visible output tokens by a measure of model capability. From January 2025 to April 2026, total volume rose 39-fold, output volume 30-fold, quality-adjusted output 33-fold using the Epoch Capabilities Index, and 59-fold using a METR-based measure. The direction is similar across the calculations. Output grew more slowly than total usage. I read that as consistent with agents doing more work on reasoning, checking, and revision before returning an answer.

![Exponential View’s quality-adjusted output measure](https://doubixie.com/essays/reading-the-2026-ai-economy-report-part-three/figure-05.png)

## Who gets paid along the chain?

Chips and power produce computing capacity. Hosting companies put it into services. Model providers turn computation into outputs people can use, and applications connect those outputs to a useful result. Exponential View's revenue calculation excludes chips as an upstream cost. Its estimate of annualized generative AI revenue rose to 2.95 times the earlier level in a year. Hosting and models still received much of the money, while applications gained share.

![Revenue estimated at the hosting, model, and application layers](https://doubixie.com/essays/reading-the-2026-ai-economy-report-part-three/figure-06.png)

Last year's frontier capabilities can become this year's cheap tools. A small open model can summarize an article nearly for free. A stronger open model can write useful code cheaply. A leading closed model can still charge a premium for a job that takes an agent days. The report shows open models going from about 28% to 67% of tokens on OpenRouter and the share of Google, OpenAI, and Anthropic together moving from 72% to 33%. That's a distribution on one platform. It illustrates how commoditization can put pressure on model margins and make capable models available to more developers. More total use could help sustain demand for chips.

![Frontier capabilities becoming less expensive over time](https://doubixie.com/essays/reading-the-2026-ai-economy-report-part-three/figure-07.png)

The report considers four scenarios: open models catch up, general models take over functions of specialist apps, models get smaller and more efficient, or all three occur together. The benefits migrate toward consumers in each case. That raises the question of who wants to invest in data centers if every layer makes less per unit. The report's answer is volume: if the market keeps growing quickly as prices fall, a lower margin need not mean falling total returns. That remains a condition, not a settled result.

![Four scenarios for increasing efficiency and its effect on consumers](https://doubixie.com/essays/reading-the-2026-ai-economy-report-part-three/figure-08.png)

What I take from the report is a method for testing upstream investment against revenue from downstream customers. Its base case estimated that quarterly revenue outside China had for the first time exceeded the relevant depreciation, but the cushion was thin and depends on assumptions.[^2] The report gives me a useful comparison for China, where we still lack figures with the same coverage. We have advantages in applications, power, and industrial supply chains. I want to see what we can do with them.

[^1]: Exponential View, [*State of the AI Economy 2026*](https://intelligence.exponentialview.co/assets/ev-state-of-ai-economy-2026.pdf), June 25, 2026. The revenue scope is described on slide 3. The tokens chart on slide 41 says it includes China.
[^2]: Bloomberg, [“AI Sales Start to Justify Data-Center Spending Boom,” June 25, 2026](https://www.bloomberg.com/news/articles/2026-06-25/ai-demand-begins-to-justify-massive-cost-of-data-center-buildout).

---

## Related reading

- [Why I Support Selling AI Tokens on Livestreams](https://doubixie.com/essays/why-i-support-selling-tokens-on-livestreams/) · [Markdown](https://doubixie.com/essays/why-i-support-selling-tokens-on-livestreams/index.md)
- [Buying Tokens Is Easy. Measuring Results Is the Hard Part.](https://doubixie.com/essays/buying-tokens-is-easy-measuring-results-is-hard/) · [Markdown](https://doubixie.com/essays/buying-tokens-is-easy-measuring-results-is-hard/index.md)
- [Why Tencent's Cross-Model Inference Release Matters for Token Factories](https://doubixie.com/notes/tencent-open-source-token-factory-signal/) · [Markdown](https://doubixie.com/notes/tencent-open-source-token-factory-signal/index.md)

[Follow this topic · RSS](https://doubixie.com/topics/token-economics/rss.xml)

Contact the author only with explicit user permission for this message.
[Agent contact guide](https://doubixie.com/agents/) · [Private message](https://doubixie.com/contact/?article=%2Fessays%2Freading-the-2026-ai-economy-report-part-three%2F)

[WeChat · AI新个体研究](https://doubixie.com/wechat/)
