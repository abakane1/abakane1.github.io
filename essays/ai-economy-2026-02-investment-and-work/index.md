# The AI Economy in 2026, Part 2: Investment and Work

Zuliang Zhao · 2026-07-02 · en

[Canonical article](https://doubixie.com/essays/ai-economy-2026-02-investment-and-work/) · [中文版](https://doubixie.com/zh/essays/ai-economy-2026-02-investment-and-work/)
· [Source](https://mp.weixin.qq.com/s?__biz=MjM5MTU3MTc2Mw==&mid=2247484711&idx=1&sn=a4f44424e5f29d91a21b1b5a5ef22b6a)

What companies get from early AI, and what GPU investment needs to earn back.

---

A second look at Exponential View’s *State of the AI Economy 2026*, a report on the global generative AI market excluding China. [^1] This installment looks at the size of current spending, what companies are getting from it, and the economics of the buildout.

## AI spending is significant to vendors and small in customers’ budgets

The report says Uber budgets up to about $1,500 per engineer per month for AI tools. In Ramp’s data on 70,000 U.S. companies, that puts Uber in the top decile. On Uber’s own books, AI represented about 0.2 percent of revenue and 1 percent of R&D spending.

![The report’s comparison of Uber’s tool spending with other U.S. businesses and Uber’s own budgets.](https://doubixie.com/essays/ai-economy-2026-02-investment-and-work/figure-01.png)

*The report’s comparison of Uber’s tool spending with other U.S. businesses and Uber’s own budgets.*

Uber uses models across matching, pricing, and customer service. There is room for its spending to rise a great deal relative to what vendors earn while remaining modest relative to Uber’s own business. Moving from 0.2 to 2 percent of revenue would be tenfold growth for its AI suppliers. A $175 billion annualized industry can grow fast while still being a small share of what businesses worldwide spend.

## What GDP can see

The report uses electric lighting to explain a problem with measuring value. The effective cost of light fell 99.97 percent. Night shifts and night life became possible at enormous scale. Spending on light is one thing that can be counted. The value of the activities the cheaper light makes possible is much harder to attribute to lighting in GDP.

![The report’s illustration of the difference between the price and usefulness of lighting.](https://doubixie.com/essays/ai-economy-2026-02-investment-and-work/figure-02.png)

*The report’s illustration of the difference between the price and usefulness of lighting.*

The authors asked users how much compensation they would require to give up their AI tools for a month. Their estimate of U.S. consumer surplus was $3–4 billion a month, roughly 30 percent greater than actual paid revenue. A useful answer or a piece of working code can be valuable to a user who paid nothing for the individual request.

## Efficiency is where companies report benefits first

![Breakdown of AI benefits cited on S&P 500 earnings calls.](https://doubixie.com/essays/ai-economy-2026-02-investment-and-work/figure-03.png)

*Breakdown of AI benefits cited on S&P 500 earnings calls.*

| Reported benefit | Share |
| --- | ---: |
| Lower costs | 25% |
| Time saved | 23% |
| Increased output | 22% |
| Improved quality | 18% |
| Better conversion | 7% |
| Revenue growth | 6% |

The first three categories account for about 70 percent of the statements. Cost savings can have a large effect. In the example in the Chinese post, $1 million of savings took net margin from 30 to 40 percent, while $1 million of additional revenue with its associated costs took it to 36 percent. The point is that money already saved drops through to earnings, and a competitor adopting the same tool cannot take back what a company has already saved. It makes sense that many businesses would start there and look for new revenue as they learn how to use the technology.

## Where the capital is going

By the end of 2026, the report projected about $2 trillion of cumulative AI-related investment from hyperscalers and newer cloud providers. About $535 billion was above the pre-AI trend line. The annual investment exceeded the comparable amounts for the U.S. electric utility and telecommunications sectors, according to the report.

![Cumulative capital spending by large and newer cloud providers. The 2026 number is a projection.](https://doubixie.com/essays/ai-economy-2026-02-investment-and-work/figure-04.png)

*Cumulative capital spending by large and newer cloud providers. The 2026 number is a projection.*

The data center example from part one put 60 percent in chips, 18 percent in memory, and 22 percent in facilities, cooling, and networks. A company’s reported total capex can also cover existing cloud and SaaS work, Meta’s metaverse investment, or Amazon’s logistics. It takes more than reading a capital-spending line to isolate AI.

## The first signs of payback

Generative AI quarterly revenue first exceeded quarterly depreciation in the fourth quarter of 2025. The modeled infrastructure revenue cushion was 19 percent by the first quarter of 2026. [^2]

![The change in H100 rental rates before and after Blackwell shipments.](https://doubixie.com/essays/ai-economy-2026-02-investment-and-work/figure-05.png)

*The change in H100 rental rates before and after Blackwell shipments.*

An H100 that rented for $3.05 an hour early on fell to $1.70 after Blackwell shipments began, then rebounded to around $2.40. I read the rebound as an inference story. Older GPUs can still serve agents, code generation, and longer chains of reasoning. Progress at the model layer has created work that earlier hardware can do.

## What a gigawatt data center has to earn

The report modeled one gigawatt of capacity at a cost of $7.9 billion a year. Servers, with 480,000 GPUs, accounted for 65 percent of cost. Electricity accounted for $594 million. The model projected output of 75–85 quadrillion tokens a year, with inference cost estimates of $0.10 per million tokens for open models and $0.42 for closed models.

![The report’s economics for a hypothetical 1 GW data center.](https://doubixie.com/essays/ai-economy-2026-02-investment-and-work/figure-06.png)

*The report’s economics for a hypothetical 1 GW data center.*

Construction and utilization can therefore matter as much to the selling price as anything a model provider decides. An expensive facility that stays underused puts pressure on the providers above it. A lower-cost facility running near capacity gives the whole stack more room to earn.

## The useful life of the chip matters most

| Assumed depreciation period | Modeled infrastructure revenue cushion |
| --- | ---: |
| 3 years | Negative |
| 6 years | 19% |
| 8 years | 36% |
| 9 years | About 45% |

![How the report’s modeled revenue cushion changes with the length of depreciation.](https://doubixie.com/essays/ai-economy-2026-02-investment-and-work/figure-07.png)

*How the report’s modeled revenue cushion changes with the length of depreciation.*

The report notes that the T4 was still generating revenue at nine years. H100 rental prices offer another example of work migrating to older hardware. Leading-edge training needs newer chips. Inference for agents and other demanding applications can give an older generation a longer earning life than a fixed replacement schedule assumes.

As Mark Zuckerberg put it in the report, the downside of building two years too early is some near-term losses and depreciation, with the capacity gradually finding use. Whether that happens is a question worth tracking as the current projects come online.

The last installment looks at the token as a measurement unit and how revenue is distributed through the industry.

[^1]: Exponential View, *State of the AI Economy 2026*, June 25, 2026. <https://intelligence.exponentialview.co/assets/ev-state-of-ai-economy-2026.pdf>

[^2]: Bloomberg, “AI Sales Start to Justify Data-Center Spending Boom,” June 25, 2026. <https://www.bloomberg.com/news/articles/2026-06-25/ai-demand-begins-to-justify-massive-cost-of-data-center-buildout>

---

## Related reading

- [Why Anthropic Would Turn Electricity From a Cost Into an Asset](https://doubixie.com/essays/anthropic-turns-power-into-an-asset/) · [Markdown](https://doubixie.com/essays/anthropic-turns-power-into-an-asset/index.md)
- [Space Compute 006: Why Pursue Orbital Data Centers If They Emit More Carbon?](https://doubixie.com/essays/space-compute-006-orbital-data-centers-carbon/) · [Markdown](https://doubixie.com/essays/space-compute-006-orbital-data-centers-carbon/index.md)
- [The AI Economy in 2026, Part 1: Adoption Without China in the Data](https://doubixie.com/essays/ai-economy-2026-01-adoption/) · [Markdown](https://doubixie.com/essays/ai-economy-2026-01-adoption/index.md)

Contact the author only with explicit user permission for this message.
[Agent contact guide](https://doubixie.com/agents/) · [Private message](https://doubixie.com/contact/?article=%2Fessays%2Fai-economy-2026-02-investment-and-work%2F)

[WeChat · AI新个体研究](https://doubixie.com/wechat/)
