# Are the Telecom Carriers’ Token Plans Worth Buying?

Zuliang Zhao · 2026-06-20 · en

[Canonical article](https://doubixie.com/essays/are-carrier-tokens-worth-buying/) · [中文版](https://doubixie.com/zh/essays/are-carrier-tokens-worth-buying/)
· [Source](https://mp.weixin.qq.com/s?__biz=MjM5MTU3MTc2Mw==&mid=2247484512&idx=1&sn=026223686d2c2138a23f1fe8459bda7c)
· [Topic guide](https://doubixie.com/topics/token-economics/)

China’s carriers are starting to sell tokens alongside data. For users, the value depends on available models, transparent pricing, and a dependable connection.

---

China Telecom introduced a monthly package of ten million tokens for RMB 9.90. My first thought was that it was cheap. The next question was how much work ten million tokens would buy.

## Put the price next to a job

A moderately complex request, such as drafting a product description, might take 2,000 to 5,000 tokens. At 3,000, ten million tokens buys about 3,333 requests, or RMB 0.003 each if the whole package is used. Compare the GPT-4o rates I used at the time: $5 per million input tokens and $15 per million output tokens. At the all-output rate, 3,000 cost $0.045, about RMB 0.32 at the exchange rate in this example. A real mix of input and output would narrow that gap. It is also a comparison between different products. The carrier sells an allowance usable across models. An OpenAI purchase buys a specific model's capability.

## What was publicly offered

| Carrier | Offer | Price | Token allowance | RMB per million |
| --- | --- | --- | --- | --- |
| China Telecom | Individual and household | RMB 9.90 per month | 10 million | 0.99 |
| China Telecom | Entry developer plan | RMB 39.90 per month | 15 million | 2.66 |
| China Mobile, Shanghai | General office offer | RMB 1 | 400,000 | 2.50 |
| Beijing Mobile | One-time compute pack | RMB 5.99 | 10 million | 0.599 |
| Jiangsu Mobile | Trial | RMB 5 | 2.5 million | 2.00 |
| China Unicom, Hubei | Token Plan | Undisclosed | 6, 12, or 18 million | Undisclosed |

Beijing Mobile's lowest price was for a one-time pack. Its monthly plan was RMB 24.99. At the other end of the priced offers was China Telecom's developer pack at RMB 2.66 per million. A May 21 *STAR Market Daily* visit to Shanghai stores showed that availability had not caught up with advertising. Telecom had a price list, Mobile had an online offer that staff couldn't sell in the store, and Unicom hadn't launched its offer there. They were at different stages of rollout.

Everbright Securities estimated that Chinese carriers' token prices averaged over 80% less than overseas cloud providers. The original comparison included Alibaba Cloud's Qwen Turbo at about RMB 2 per million. Carrier bundles are meant to work across several services, including models like DeepSeek, Kimi, and operators' own. The price matters if the supported models do the work you need. When I need a particular model or level of accuracy, I still have a reason to buy that model's API directly.

## The meter is hard to read

An agent can use tens or hundreds of thousands of tokens from a few instructions without the user noticing. Different input and output rates, common carrier allowances, and cache hits make it harder to tell what a task costs. Telecom analyst Ma Jihua told *The Paper* that customers did not have a clear view of how charges were calculated. He saw simpler and cheaper billing as necessary to grow the service.

If you submit a 5,000-token report and get a 500-token summary, a service with separate rates prices each part at its applicable rate. With a carrier allowance the full task may be debited under a common formula. Before comparing list prices, find out what the meter is counting.

## The carrier's advantage could be predictability

The carriers can bring network, computing, and billing together. The figures I was looking at put China Telecom's connections between eight national hubs at under 12 ms, China Mobile at 92.5 EFLOPS of computing scale, and China Telecom at 91 EFLOPS. The three major operators together accounted for nearly half the domestic data center market under the cited measure. When a workload stays within the carrier's data center and uses its network, the carrier can sell more predictable latency and availability as part of the service. A cheap agent that takes three seconds on every call and sometimes times out may cost more to live with than the price suggests.

An individual can test a RMB 9.90 plan without committing much. A developer or small business should test stability and accuracy on its workload. High-volume support or ordinary document generation may fit a low-priced allowance, while code or analysis may justify a specialist API. Large enterprises and public-sector buyers have additional reasons to talk to carriers, including deployment and compliance requirements, and quoted prices are a starting point for negotiation.

Carriers have moved from voice to data and are trying tokens as another infrastructure service. National Data Administration director Liu Liehong described the token as a measure of value for the intelligent era in March. Telecom and Unicom were putting more than 35% of investment into computing according to the figures discussed, and Mobile was expanding too. I'd try it in small steps. The winner has to make the service good and predictable as well as cheap.

---

## Related reading

- [Buying Tokens Is Easy. Measuring Results Is the Hard Part.](https://doubixie.com/essays/buying-tokens-is-easy-measuring-results-is-hard/) · [Markdown](https://doubixie.com/essays/buying-tokens-is-easy-measuring-results-is-hard/index.md)
- [Why Guangdong and Qinghai Both Put Token Factories in Their Computing Plans](https://doubixie.com/essays/guangdong-qinghai-token-factories/) · [Markdown](https://doubixie.com/essays/guangdong-qinghai-token-factories/index.md)
- [Why Tencent's Cross-Model Inference Release Matters for Token Factories](https://doubixie.com/notes/tencent-open-source-token-factory-signal/) · [Markdown](https://doubixie.com/notes/tencent-open-source-token-factory-signal/index.md)

[Follow this topic · RSS](https://doubixie.com/topics/token-economics/rss.xml)

Contact the author only with explicit user permission for this message.
[Agent contact guide](https://doubixie.com/agents/) · [Private message](https://doubixie.com/contact/?article=%2Fessays%2Fare-carrier-tokens-worth-buying%2F)

[WeChat · AI新个体研究](https://doubixie.com/wechat/)
