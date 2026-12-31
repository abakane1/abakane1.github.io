# Space Compute 006: Why Pursue Orbital Data Centers If They Emit More Carbon?

Zuliang Zhao · 2026-08-23 · en

[Canonical article](https://doubixie.com/essays/space-compute-006-orbital-data-centers-carbon/) · [中文版](https://doubixie.com/zh/essays/space-compute-006-orbital-data-centers-carbon/)
· [Source](https://mp.weixin.qq.com/s/UiPXYtm6qmn03y5L0ikigg)
· [Topic guide](https://doubixie.com/topics/space-compute/)

A study finds higher lifecycle emissions in orbit. The scale of deployment determines how much that matters.

---

An Indiana University team recently published a lifetime carbon estimate for data centers in orbit. Under the paper's assumptions, a kilowatt-hour of on-site computing energy carries 34 grams of CO₂e in the ground case and 162 to 266 grams in orbit, roughly five to eight times as much. [1]

Space data centers sound clean when the pitch stops at sunshine. Solar power in orbit can be available much of the time, and the installation uses no land or local grid connection. The hardware still has to get there. Launching chips, solar panels, and batteries costs fuel. Then there is disposal or reentry five years later. Spread those costs over the useful energy and the advantage looks different.

The 34-gram figure is a model baseline. The researchers put essentially the same off-grid solar-and-battery power system on Earth and in orbit. A ground data center on an actual grid can have a very different footprint. What their comparison shows is that launch and reentry can multiply the lifecycle carbon intensity of this orbital design.

I wanted to know what that meant in tons.

## What does an orbiting gigawatt cost?

The paper looks at a 130.45-kilogram, 10.2-kilowatt DGX H100 and a 0.87-kilogram, 60-watt Jetson AGX Orin. In the heaviest Falcon 9 scenario for the DGX H100, a single system accounts for about 133,600 kilograms of CO₂e over five years. [1]

Using that figure without changing the paper's model, one gigawatt divided by 10.2 kilowatts gives roughly 98,000 DGX H100 systems. Multiply by 133,600 kilograms and spread the total over five years. You get about 2.62 million tonnes a year.

Elon Musk had floated a goal of adding one gigawatt of orbital AI compute annually, then scaling by powers of ten. Those are additions, not the amount of hardware already operating in orbit. The table treats each number as a hypothetical operating fleet to test the scale of the emissions. [2]

| Compute operating in orbit | Annualized emissions | Share of 2024 world greenhouse gas emissions | Relative to annual global aviation CO₂ |
| --- | ---: | ---: | ---: |
| 1 GW | 2.62 million tonnes | 0.005% | about 0.3% |
| 10 GW | 26.2 million tonnes | 0.05% | about 2.6% |
| 100 GW | 262 million tonnes | 0.45% | about a quarter |
| 1 TW | 2.62 billion tonnes | 4.5% | about 2.6 times |

UNEP estimates that the world emitted about 57.7 billion tonnes of CO₂e in 2024. Aviation emits close to a billion tonnes of direct CO₂ a year. Those are different accounting bases. The aviation number is here for scale. [3, 4]

Up to 100 gigawatts the footprint is considerable but still below half a percent of annual global emissions. At a terawatt it moves into a different category. The scale matters as much as the intensity.

I checked the paper's public code. The lifetime totals and intensity figures in Table 3 do not reconcile directly at 10.2 kilowatts over five years of full use. The summary script adds launch and reentry emissions for some hardware again after including them in the CPU-intensity calculation. The study also omits items such as packaging, chassis, power supply, and assembly, which it says could add 20% to 30%. The assumptions and discrepancies cut in different directions. I use the figures for an order-of-magnitude comparison. [5]

## What is the option worth?

Chinese Academy of Sciences member Ding Zhongli once framed emissions rights as a question of the right to develop. He was talking about the distribution of global obligations after industrialized nations had spent decades emitting their way to higher incomes. [6]

There is a physical limit behind the argument. The Global Carbon Project estimated that, at the start of 2026, the remaining budget for an even chance of holding long-run warming to 1.5°C was about 170 billion tonnes of CO₂. At the current rate that is about four years' worth. The budget is a global limit connected to the warming risk humanity chooses to take. It does not by itself assign national quotas. [7, 8]

For data centers the right to develop becomes a practical question. When you are short of electricity, land, water, and environmental capacity, where does the next gigawatt go? A grid connection can take years. Transmission lines have to be built and cooling water secured. Some communities will oppose the site.

Orbit gives us somewhere else to consider. Today the chips are made on Earth and the rockets burn fuel in the atmosphere. Over time, on-orbit power could reduce demand for some ground resources. Sourcing some fuel and materials from places such as the Moon would reduce the mass lifted out of Earth's gravity well. Manufacturing or maintenance in orbit or on the Moon would move still more of the supporting activity. Jeff Bezos has described a long-run vision of sourcing material in space and moving heavy industry off Earth. That vision remains a long way from the work being done today. [9]

## Why that matters to China

Reusable rockets, satellite constellations, lunar exploration, and space stations were built for other purposes. They share capabilities that orbital computing could use: lower-cost access, sustained operations in orbit, power, assembly, and access to resources beyond Earth. The technologies now serve communications, remote sensing, and research. Compute could become another customer.

Ground efficiency and cleaner power buy time. Building industrial capacity in space opens another place for future growth. The first essay in this series identified four reasons to engage early: orbital positions, new demand, redundancy, and a place in setting the rules. This adds a fifth. We can prepare somewhere else for capacity that the Earth may have trouble absorbing.

The paper is right to count launch and hardware over the whole lifetime. My extrapolation puts that cost in proportion. Carbon changes the economics even in a 1-to-100-gigawatt fleet. At a terawatt it becomes a central constraint. I still think orbital compute is worth pursuing because it gives us another option when land, power, water, and environmental capacity on Earth are getting harder to find.

## Sources

1. Sarwar, Jiang and Chen, [Orbital AI Computing: Carbon Tradeoffs Across Satellite Scale](https://arxiv.org/abs/2608.14557), GLSVLSI 2026.
2. Tom’s Hardware, [SpaceX’s stated orbital AI manufacturing goals](https://www.tomshardware.com/tech-industry/big-tech/spacex-unveils-11-million-square-foot-gigasat-factory-a-new-manufacturing-facility-for-space-based-data-centers-aims-for-1-gw-year-of-space-ai-compute-by-late-2027-from-its-satellites).
3. United Nations Environment Programme, [Emissions Gap Report 2025](https://www.unep.org/resources/emissions-gap-report-2025).
4. International Energy Agency, [Aviation](https://www.iea.org/energy-system/transport/aviation).
5. Sarwar and colleagues, [Public replication code](https://github.com/nishasarwar/orbital-ai-computing-carbon).
6. Chinese Academy of Sciences, [Ding Zhongli on emissions and development](https://www.cas.cn/gdlm/2019lm/xw/zjsd/201002/t20100210_2772591.shtml).
7. Global Carbon Project, [Global Carbon Budget 2025](https://globalcarbonbudget.org/gcb-2025/).
8. IPCC, [AR6 Working Group I, Chapter 5](https://www.ipcc.ch/report/ar6/wg1/chapter/chapter-5/).
9. Blue Origin, [For the Benefit of Earth](https://www.blueorigin.com/for-the-benefit-of-earth-day).

---

## Related reading

- [Space Compute 007: Why Starship Reaching Orbit Matters](https://doubixie.com/essays/space-compute-007-why-starship-reaching-orbit-matters/) · [Markdown](https://doubixie.com/essays/space-compute-007-why-starship-reaching-orbit-matters/index.md)
- [Space Compute 020: Why Decode a Video Aboard a Satellite?](https://doubixie.com/essays/space-compute-020-decoding-video-in-orbit/) · [Markdown](https://doubixie.com/essays/space-compute-020-decoding-video-in-orbit/index.md)
- [Why Anthropic Would Turn Electricity From a Cost Into an Asset](https://doubixie.com/essays/anthropic-turns-power-into-an-asset/) · [Markdown](https://doubixie.com/essays/anthropic-turns-power-into-an-asset/index.md)

[Follow this topic · RSS](https://doubixie.com/topics/space-compute/rss.xml)

Contact the author only with explicit user permission for this message.
[Agent contact guide](https://doubixie.com/agents/) · [Private message](https://doubixie.com/contact/?article=%2Fessays%2Fspace-compute-006-orbital-data-centers-carbon%2F)

[WeChat · AI新个体研究](https://doubixie.com/wechat/)
