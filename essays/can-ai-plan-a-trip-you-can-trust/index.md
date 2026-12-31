# Can AI Plan a Trip You Can Trust?

Zuliang Zhao · 2026-06-03 · en

[Canonical article](https://doubixie.com/essays/can-ai-plan-a-trip-you-can-trust/) · [中文版](https://doubixie.com/zh/essays/can-ai-plan-a-trip-you-can-trust/)
· [Source](https://mp.weixin.qq.com/s?__biz=MjM5MTU3MTc2Mw==&mid=2247484346&idx=1&sn=98c81ebdb8e5f21890a3abb35c1fc98a)

A travel benchmark tests whether agents can use noisy web pages to plan a real trip. I want AI to do the first pass and leave room to improvise.

---

When I used Baidu to look something up, the little “ad” label was at least a visible sign that someone had paid for that result. Ask an AI for three days in Hangzhou and it can hand over a finished itinerary. You might never see which pages were advertisements or how it decided whether to trust them. Planning gets easier, and seeing where the information came from gets harder.

## Test an agent against messy pages

Researchers at the Chinese Academy of Sciences' Institute of Information Engineering and Alibaba's Amap team built a benchmark called VeriTrip.[^1] They gathered 8,210 documents and 4,146 images across 15 cities from travel and social sources, including Ctrip, the 12306 rail service, and Xiaohongshu. They left in outdated descriptions, contradictions, and other noise. They wanted to see how a model would handle the pages people actually encounter.

![VeriTrip benchmark construction and itinerary test setup](https://doubixie.com/essays/can-ai-plan-a-trip-you-can-trust/figure-01.jpg)

A task might start with a cropped or unclear photo of a destination and several requirements, such as duration, costs, party size, and dietary preferences. The agent has to identify the location, look up transport and hotels, and put the results into an itinerary. The benchmark checks facts cell by cell, including travel identifiers, prices, and times. Among 11 models, Claude 4.5 Sonnet reached 68.6% factual reliability and 50% preference fulfillment on complex tasks. Those are separate scores. Even the best result on the factual measure left a lot of work for the traveler to check.

![Distribution of errors found in the VeriTrip tasks](https://doubixie.com/essays/can-ai-plan-a-trip-you-can-trust/figure-02.png)

An incorrect fare or departure time is easy to recognize as a serious error. Other mistakes are less obvious, like suggesting a stay at a site far shorter than what official guidance calls for. Knowing that a shape in a photograph is a bronze object can be a start. With visual search the tested agent could locate the attraction in an example; without it, it could recognize the type of object and run out of time without identifying the place.

## Losing the facts or losing the point

On simpler tasks, the models sometimes got fewer facts right. One explanation offered by the study is that they consulted their memory instead of searching. The moment a first search failed, some models fell back on what sounded plausible. I've seen people do a version of that when a report needs one more data point and the actual source is hard to find.

The reverse can happen too. In the study, OpenAI's o3 went from 55.38% preference fulfillment on simple tasks to 27.57% on complex ones, down almost 28 percentage points. A model can spend enough attention on which train runs when to forget which food you asked for. I do something similar when I interrupt myself to look up a term in a paper and end up reading three other things without finishing it. The study describes a tradeoff between checking details and keeping an overall plan faithful to somebody's intent.

![Examples of wrongly formatted output and a train result for the wrong date](https://doubixie.com/essays/can-ai-plan-a-trip-you-can-trust/figure-03.jpg)

GPT-4o once copied formatting instructions into the itinerary. Qwen-VL-Max included a train number from the wrong date. In another case, the itinerary was supposed to be for Boston, but the picture showed Griffith Observatory in Los Angeles. The agent recognized an observatory and tried to make the Prudential Center Skywalk fit the clue. A polished itinerary can hide errors of quite different kinds.

## The trip begins after the itinerary

This is a benchmark, and it tells us much more about problems than about how to avoid all of them. People planning trips also have to contend with promotions, dubious reviews, and shops whose hours have changed. We look around enough to orient ourselves, get there, and change our plans. You may find the shop has closed or the road is being repaired, take another turn, and find something to write home about that wasn't in any guide.

AI can take on the slow work of scanning many posts, avoiding obvious problems, and putting the first rough plan on paper. I'll still check the bookings and the facts that can break the trip. The rest is what happens after leaving the house. A plan can get me started. I still take the trip.

[^1]: [*VeriTrip: A Verifiable Benchmark for Travel Planning Agents over Unstructured Web Corpora*](https://arxiv.org/html/2605.28683v1), May 27, 2026. The cited results come from Table 4. The paper evaluates a frozen evidence corpus rather than real-time booking. The original edition also references [TravelPlanner](https://osu-nlp-group.github.io/TravelPlanner) and [ChinaTravel](https://arxiv.org/abs/2412.13682).

---

## Related reading

- [Protect Your Curiosity in the AI Era](https://doubixie.com/notes/protect-your-curiosity-in-the-ai-era/) · [Markdown](https://doubixie.com/notes/protect-your-curiosity-in-the-ai-era/index.md)
- [One Year of OpenClaw](https://doubixie.com/notes/one-year-of-openclaw/) · [Markdown](https://doubixie.com/notes/one-year-of-openclaw/index.md)
- [The First Time I Considered Building My Own Agent Workbench](https://doubixie.com/notes/building-my-own-agent-workbench/) · [Markdown](https://doubixie.com/notes/building-my-own-agent-workbench/index.md)

Contact the author only with explicit user permission for this message.
[Agent contact guide](https://doubixie.com/agents/) · [Private message](https://doubixie.com/contact/?article=%2Fessays%2Fcan-ai-plan-a-trip-you-can-trust%2F)

[WeChat · AI新个体研究](https://doubixie.com/wechat/)
