# Space Compute 002: What a $2 Trillion SpaceX Tells Us About Planning Projects

Zuliang Zhao · 2026-05-25 · en

[Canonical article](https://doubixie.com/essays/space-compute-002-planning-projects/) · [中文版](https://doubixie.com/zh/essays/space-compute-002-planning-projects/)
· [Source](https://mp.weixin.qq.com/s?__biz=MjM5MTU3MTc2Mw==&mid=2247484164&idx=1&sn=4f6c49a45f75c1f2685c9e1ab2431d8c)
· [Topic guide](https://doubixie.com/topics/space-compute/)

Large projects can grow by testing small, useful parts and recombining what survives.

---

SpaceX was approaching its IPO when I wrote this. Plenty of people were discussing the finances, technology, and stock. I wanted to look at it as someone who studies how large projects are planned. How does a project that looks impossibly large get started?

I think there are four parts. Pick a future worth working toward. Break it into the smallest projects people can carry out and give each enough attention to succeed. Let the market expose the ones that fail and keep what they learned or built. As enough pieces work, combine them into something that couldn’t have been started as a single project.

## What SpaceX has across the chain

In the first article I divided space compute into five layers. SpaceX had different pieces moving at each of them.

- **Launch.** Falcon 9 was credited with 652 launches and a success rate above 99 percent. Starship V3’s design called for a payload of more than 100 metric tons and a target launch cost of $100–500 per kilogram. For comparison, the article cited $54,500 for the Space Shuttle. The FAA had approved up to 25 Starship launches a year from Starbase. These figures distinguish a record of flight from the costs and capacity Starship is intended to reach. [^1]
- **Computing payload.** Terafab’s stated plan was to produce one terawatt a year of computing hardware, with 80 percent intended for space. Radiation, thermal swings, and rejecting heat in a vacuum may call for chips and systems designed for that environment. The capacity was a project target. [^2]
- **Satellite platform.** The Redmond factory was reported to make about 70 Starlink satellites a week, with more than 10,000 produced and an estimated unit cost of $1–1.5 million. A constellation built at that scale can keep serving users when an individual unit fails.
- **Transport.** SpaceX had deployed laser links within its constellation, with around 9,600 satellites in orbit in the snapshot used for this article. Coordinating those links across a large network is engineering it can draw on.
- **Applications.** Orbiting data centers belong here. SpaceX’s filing warned that they might never be commercially viable. It had applied to the FCC for a constellation of up to a million satellites and planned to dedicate hardware capacity to space. Those are commitments to explore the field. Starcloud’s CEO estimated that a launch cost around $1,000 per kilogram would matter to the economics. [^3] [^4]

Blue Origin proposed about 51,600 satellites for Project Sunrise and still needed a reliable launch cadence from New Glenn at that point. Starcloud had flown a test satellite with an H100. The company was valued at about $1.1 billion after 17 months and its CEO said the venture would struggle to compete on energy costs until Starship flew frequently. Google’s Project Suncatcher could draw on its TPUs and on Planet’s satellite expertise, while relying on someone else for launch. SpaceX already had something of its own to contribute at each layer. [^4] [^5] [^6]

## What survives a failed line of work?

xAI started in July 2023 with 11 cofounders in the group the original followed. It invested heavily in Colossus and repeatedly improved Grok to compete at the frontier. By the end of March 2026, all 11 on that count had left, and the reports I drew on said more than 80 people had departed. Pretraining lead Juntang Zhuang announced his departure in May. [^7]

SpaceX agreed to acquire xAI in an all-stock deal in February 2026, at a reported combined valuation of $1.25 trillion. [^8] Whatever you think of Grok’s prospects, the GPU cluster, cooling systems, and operating expertise at Colossus were still there. Compute could be rented and adjacent teams could use what Colossus had taught them. That is why I think of it as a source of capability for a possible orbital project. The operating data center is on Earth. The potential combination with Terafab, Starship, and Starlink is still something to build and test.

The filing warned that orbital compute had no revenue. The satellite application and chip work moved at the same time. There was room to learn from each while the overall business case was uncertain.

## The value of having more pieces to work with

A $1.1 billion Starcloud and an indicative $2 trillion SpaceX valuation are very different snapshots. The difference I care about is which capabilities each can combine. Launch, satellite manufacturing, data links, and operations can be recombined in projects that a company without them would have to build through partners. An application for scarce orbit and spectrum adds another option if it receives the necessary approvals.

Musk has tried several things at once before. The account cited in this article puts the allocation of about $180 million from PayPal at roughly $100 million for SpaceX, $70 million for Tesla, and $10 million for SolarCity. [^9] By the time of writing, Tesla and SpaceX had built businesses at scale. Tesla had absorbed SolarCity, and SpaceX had brought in xAI. Neuralink and the Boring Company were still working out where they would fit. Work in one venture can outlast that venture’s original plan.

I think this is an important part of patient capital. Waiting ten years can be useful. So can collecting what worked in unsuccessful projects and putting it where it will help. The team that remains may be stronger because it brings along things learned from the projects that didn’t. Give the experiments a real chance, and find out how far the successful ones can go.

[^1]: SpaceX on Starship and Teslarati on the FAA’s Starbase launch authorization. <https://www.spacex.com/vehicles/starship> <https://www.teslarati.com/spacex-faa-approval-25-starship-launches/>

[^2]: Cailian Press on Terafab, March 22, 2026. <https://www.cls.cn/detail/2320459>

[^3]: The Next Web on orbital compute risk disclosures in the SpaceX filing. <https://thenextweb.com/news/spacex-orbital-data-centres-ipo-risk-disclosure>

[^4]: TechCrunch and Observer interviews with Starcloud, March 30, 2026. <https://techcrunch.com/2026/03/30/starcloud-raises-170-million-series-a/> <https://observer.com/2026/03/starcloud-ceo-philip-johnston-nvidia-space-data-center/>

[^5]: The Paper, on Blue Origin’s Project Sunrise, March 29, 2026. <https://m.thepaper.cn/newsDetail_forward_32849133>

[^6]: OFweek, on Google’s Project Suncatcher, November 14, 2025. <https://m.ofweek.com/ai/2025-11/ART-201714-8130-30673752.html>

[^7]: BAAI community and TMTPost reporting on xAI personnel departures. <https://hub.baai.ac.cn/view/53510> <https://www.tmtpost.com/agent/ai-article?id=15960>

[^8]: Financial reporting on SpaceX’s February 2026 all-stock acquisition of xAI.

[^9]: Wikipedia’s summary of Elon Musk’s business career and Chinese reporting cited in the original.

---

## Related reading

- [Space Compute 001: What a $200-per-Kilogram Launch Would Mean](https://doubixie.com/essays/space-compute-001-200-dollars-per-kg/) · [Markdown](https://doubixie.com/essays/space-compute-001-200-dollars-per-kg/index.md)
- [Space Compute 020: Why Decode a Video Aboard a Satellite?](https://doubixie.com/essays/space-compute-020-decoding-video-in-orbit/) · [Markdown](https://doubixie.com/essays/space-compute-020-decoding-video-in-orbit/index.md)
- [Space Compute 003: The Supply Chain Behind SpaceX’s Listing](https://doubixie.com/notes/space-compute-003-opportunities-behind-spacexs-listing/) · [Markdown](https://doubixie.com/notes/space-compute-003-opportunities-behind-spacexs-listing/index.md)

[Follow this topic · RSS](https://doubixie.com/topics/space-compute/rss.xml)

Contact the author only with explicit user permission for this message.
[Agent contact guide](https://doubixie.com/agents/) · [Private message](https://doubixie.com/contact/?article=%2Fessays%2Fspace-compute-002-planning-projects%2F)

[WeChat · AI新个体研究](https://doubixie.com/wechat/)
