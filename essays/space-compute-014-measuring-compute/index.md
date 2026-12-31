# Space Compute 014: How Should We Measure Compute in Orbit?

Zuliang Zhao · 2026-11-16 · en

[Canonical article](https://doubixie.com/essays/space-compute-014-measuring-compute/) · [中文版](https://doubixie.com/zh/essays/space-compute-014-measuring-compute/)
· [Source](https://mp.weixin.qq.com/s?__biz=MjM5MTU3MTc2Mw==&mid=2247485961&idx=1&sn=c877b121b22f91aa838a7901b1cb13a9)
· [Topic guide](https://doubixie.com/topics/space-compute/)

Power, throughput, model size, and actual task performance tell us different things. What would a shared standard measure?

---

On November 10, a GF Securities research report projected that SpaceX could deploy about 5 GW of space computing by 2028, equivalent to roughly 10,000 racks of equipment.[^1]

![Excerpt of GF Securities' projection for SpaceX](https://doubixie.com/essays/space-compute-014-measuring-compute/figure-01.jpg)

*The key sentence from the publicly republished report. The 5 GW figure is a deployment forecast. Source: Jiuyan Gongshe, November 10, 2026.*

In February, Science and Technology Daily used a different set of numbers to report on the first launch of the Three-Body Computing Constellation. It cited up to 744 TOPS for one satellite and 5 POPS across the constellation in orbit.[^2]

![Excerpts from the report on the Three-Body Computing Constellation](https://doubixie.com/essays/space-compute-014-measuring-compute/figure-02.jpg)

*Two excerpts from the original report, republished by Xinhua on February 13, 2026.*

One figure was a projection and the others were reported in-orbit figures. But even if we set the stage of the projects aside, we're still left with a question. Why is one measured in GW and the other in TOPS? How many POPS would you get from 5 GW? I got stuck on the units.

![Launch-video still used by Starcloud for its Starcloud-1 project page](https://doubixie.com/essays/space-compute-014-measuring-compute/figure-03.jpg)

*The frame is marked Bandwagon-4. Source: Starcloud. It shows a launch, without computing performance data.*[^3]

## Five ways to measure a project

| Measure | Examples | What it tells you |
| --- | --- | --- |
| Hardware count | Satellites, racks, or chips. The Three-Body constellation first launched 12 satellites, while Starcloud-1 carried an H100. | How much hardware is in orbit or slated for deployment. Capability still depends on the configuration. |
| Power capacity | kW, MW, or GW, such as GF Securities' 5 GW projection. | The amount of power supplied or consumed. The system boundary matters, as does the distinction between peak and sustained capacity. |
| Compute throughput | TOPS, POPS, or FLOPS, such as 744 TOPS or 5 POPS. | Operations per second at a stated operation type, precision, and test condition. |
| Model size | Parameter count, such as the Three-Body constellation's 8-billion-parameter model. | The size of a model. Speed and throughput require separate measures. |
| Task performance | Processing time or recognition accuracy. | How quickly a specific job gets done and how good the result is. |

A new kind of infrastructure is borrowing the measures of the industries that build it. The power industry measures watts. The computing industry counts operations. The space industry counts satellites. Each measure captures one part of the system. The difficulty is in tying them together.

## Why the measures differ

Lenovo lists the same NVIDIA B200 at 2.25 PFLOPS for dense FP16 computation and 18 PFLOPS for FP4 computation with structured sparsity. The advertised figure moves by a factor of eight when the precision and computation conditions change, with the very same hardware. Lower precision and sparsity are useful under the right conditions. How much speed they deliver depends on the job.[^4]

![Lenovo's B200 specifications](https://doubixie.com/essays/space-compute-014-measuring-compute/figure-04.jpg)

*Figures before and after the slash correspond to operation without and with structured sparsity. Source: Lenovo Press.*

Even that performance requires the satellite to supply power and remove heat. A larger compute payload means sizing the solar arrays, energy storage, distribution, and radiators accordingly. That's why power is a practical starting point for engineering and construction.

![Early SpaceX AI1 concept showing the relationships among solar arrays, payload, and radiators](https://doubixie.com/essays/space-compute-014-measuring-compute/figure-05.jpg)

*Concept illustration, with annotations from the original article. Source: Light Reading, August 25, 2026. It depicts an early configuration.*[^5]

Different businesses also need different figures. The GF Securities report estimated capacity from rack counts and power before turning to printed circuit boards, cooling, assembly, and solar supply chains. A GW estimate helps those businesses gauge demand for components. The computer supplier cares about performance. The customer cares about how long a job takes, how well it is done, and what it costs.

![Supply-chain excerpt from the publicly republished GF Securities report](https://doubixie.com/essays/space-compute-014-measuring-compute/figure-06.jpg)

*The excerpt shows the categories the report examines. Source: Jiuyan Gongshe, November 10, 2026.*

## A common measure for computing

I think mature infrastructure will need measures that everyone can use, with computation at the center. GW tells you how much power there is. The conversion to computing capacity depends on chips, software, and workload. Tokens are closer to the inputs and outputs of a model, but a token across different models and jobs makes a poor basis for comparing all computing.

Operations are closer to the underlying resource. We still have to agree on operation types, precision, and test methods before the same capability on different devices becomes comparable. TOPS and FLOPS give us a place to start. Beyond them, we need common standards for capability, quality, and delivery.

Electricity offers an analogy. Power plants use different equipment, and every factory consumes electricity in its own way. There are common ways to measure power and energy, along with standards for validating meters. A factory can account for its usage and costs without studying each power station's generator design.[^6][^7]

![Mechanical electricity meter](https://doubixie.com/essays/space-compute-014-measuring-compute/figure-07.jpg)

*Stock photo from the US Energy Information Administration's guide to electricity measurement.*

Computing could become a broadly available resource in the same way. Whether it comes from the ground or from orbit, and whatever chip provides it, a buyer should be able to get the capacity they need and know what they've bought.

I sometimes ask what is missing from an industry by picturing where it could go. Imagine the computing behind digital services operating in space, large facilities spread across orbit, and more room on Earth for people to live, work, and spend time together. When we look up, we might see a place to explore as well as infrastructure supporting those activities.

I find that a beautiful idea. People on Earth could use computing from orbit the way we use electricity today. A common standard for measuring operations across different systems would bring it a step closer.

[^1]: [Public reproduction of GF Overseas Electronics and Communications' report](https://www.jiuyangongshe.com/a/3ftplwyt15f).
[^2]: Science and Technology Daily, [report on the Three-Body Computing Constellation, republished by Xinhua](https://www3.xinhuanet.com/tech/20260213/269a5565afda44a48c527c05f9868cfb/c.html).
[^3]: [Starcloud-1, project page](https://www.starcloud.com/starcloud-1).
[^4]: Lenovo Press, [NVIDIA B200 specifications](https://lenovopress.lenovo.com/lp2226-thinksystem-nvidia-b200-180gb-1000w-gpu).
[^5]: Light Reading, [early SpaceX AI1 concept image](https://www.lightreading.com/satellite/with-nvidia-on-board-spacex-orbital-data-centers-to-hit-significant-scale-in-2028).
[^6]: US Energy Information Administration, [“Measuring electricity”](https://www.eia.gov/energyexplained/electricity/measuring-electricity.php).
[^7]: International Electrotechnical Commission, [electricity meter standard IEC 62053-21](https://webstore.iec.ch/en/publication/28660).

---

## Related reading

- [Space Compute 015: Zhongke Tiansuan’s Route From Onboard Computers to a Platform](https://doubixie.com/essays/space-compute-015-zhongke-tiansuan/) · [Markdown](https://doubixie.com/essays/space-compute-015-zhongke-tiansuan/index.md)
- [Space Compute 013: Chenguang-1 and the Ability to Choose](https://doubixie.com/essays/space-compute-013-chenguang-1/) · [Markdown](https://doubixie.com/essays/space-compute-013-chenguang-1/index.md)
- [Why Guangdong and Qinghai Both Put Token Factories in Their Computing Plans](https://doubixie.com/essays/guangdong-qinghai-token-factories/) · [Markdown](https://doubixie.com/essays/guangdong-qinghai-token-factories/index.md)

[Follow this topic · RSS](https://doubixie.com/topics/space-compute/rss.xml)

Contact the author only with explicit user permission for this message.
[Agent contact guide](https://doubixie.com/agents/) · [Private message](https://doubixie.com/contact/?article=%2Fessays%2Fspace-compute-014-measuring-compute%2F)

[WeChat · AI新个体研究](https://doubixie.com/wechat/)
