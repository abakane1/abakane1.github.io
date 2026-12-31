# CXMT’s LPDDR6 Debut and Its Bid to Become the Fourth Pillar of Memory

Zuliang Zhao · 2026-09-01 · en

[Canonical article](https://doubixie.com/essays/cxmt-lpddr6-and-the-fourth-pole/) · [中文版](https://doubixie.com/zh/essays/cxmt-lpddr6-and-the-fourth-pole/)
· [Source](https://mp.weixin.qq.com/s/JbZigMMMTUoJyCLygyc0rw)

The Xiaomi launch, Apple’s supplier tests, and a lawsuit point to a bid for a lasting role beyond commodity DRAM.

---

I’ve been following memory chips for a while, including CXMT, HBM, Apple’s supplier qualification, and the DRAM cycle. This is where that research stood at the end of August. It is for reference and does not constitute investment advice.

On the evening of August 28, CXMT disclosed its first half-year report as a publicly listed company. One line said that its in-house LPDDR6 had been sampled to key customers, with a peak data rate of 12,800 Mbps and capacity of up to 16 GB. [^1]

A day later CXMT announced on Weibo that it had begun mass production and that the Xiaomi 18 Fold would be among the first devices to use it. Xiaomi confirmed a September launch. Lei Jun called it “quite an achievement.” [^2] The filing covered the first half of the year. The next day’s announcement described a device due in September. Those are different points in the product cycle.

![CXMT announces LPDDR6 mass production and the Xiaomi 18 Fold debut. Source: CXMT’s official Weibo, reproduced by Securities Times.](https://doubixie.com/essays/cxmt-lpddr6-and-the-fourth-pole/figure-01.png)

*CXMT announces LPDDR6 mass production and the Xiaomi 18 Fold debut. Source: CXMT’s official Weibo, reproduced by Securities Times.*

Two other developments made the announcement more interesting to me. Apple was reportedly testing CXMT’s DRAM and had gone so far as to lobby the U.S. government over sourcing from the company. On August 28, CXMT sued the U.S. Department of Defense over its inclusion on the Section 1260H list of “Chinese military companies.” Taken together, the three developments represent three things CXMT is seeking: a place in leading-edge products, credibility with major customers, and room to operate internationally.

CXMT is already ranked fourth in DRAM by sales. It’s trying to become a fourth pillar of the industry. Those are different things.

## Which “first” did CXMT get?

SK hynix announced in March that it had completed development and validation of LPDDR6 on its 1c process. It disclosed a base operating rate above 10.7 Gbps, a density of 16 Gb, and plans to complete production readiness in the first half and begin supplies in the second. A subsequent industry report also said SK hynix intended to supply initial LPDDR6 to Xiaomi. The company didn’t confirm the customer, but Xiaomi may have been working with more than one supplier. [^3]

![1c LPDDR6 product photograph from SK hynix. Source: SK hynix Newsroom.](https://doubixie.com/essays/cxmt-lpddr6-and-the-fourth-pole/figure-02.png)

*1c LPDDR6 product photograph from SK hynix. Source: SK hynix Newsroom.*

SK hynix announced development and validation earlier, and trade reporting put its target specifications higher. CXMT made the first public mass-production announcement and secured a spot in Xiaomi’s flagship launch. A chip sample and a component that can ship in a phone face different tests. The latter needs customer validation, integration with the processor, and evidence that the supplier can meet recurring orders.

The 18 Fold had yet to go on sale in September as this was written. CXMT had disclosed no shipment quantities, yields, or per-bit cost, and we didn’t know who the next LPDDR6 customer would be. The Xiaomi announcement shows that CXMT can follow the latest mobile memory generation into a real product. It leaves the scale and economics open.

That led me to a question. Why did a company still catching up in advanced processes and HBM get to commercial LPDDR6 deployment first?

## Why memory suppliers have more leverage

In “Where Is Memory Headed?”, the memory analyst Jukan explains why suppliers that used to live at the mercy of the cycle have gained room to negotiate with customers. [^4]

Conventional DRAM is a commodity. Comparable parts let buyers move between suppliers. When supply is tight, profits rise quickly. When there is too much capacity, prices can fall to cash cost. Manufacturing expertise and large plants do not change those rules on their own.

HBM does. Stack height, capacity, speed, power, and packaging have to be planned with the GPU and the system. Validation takes longer and switching suppliers costs more. Each generation ties up wafer capacity, advanced packaging, and engineering time from both parties.

![SK hynix displayed HBM4 and HBM3E at MWC 2026. Source: SK hynix Newsroom.](https://doubixie.com/essays/cxmt-lpddr6-and-the-fourth-pole/figure-03.png)

*SK hynix displayed HBM4 and HBM3E at MWC 2026. Source: SK hynix Newsroom.* [^5]

Jukan cited a forecast that effective DRAM supply growth might be only about 1 percent even as capital expenditure rises, partly because HBM consumes more wafer capacity. That’s one forecast, but the mechanism is worth watching. HBM can raise the value of high-end memory while tightening the supply of more conventional products.

He also reported, drawing on his own sources, that some AI companies wanted NVIDIA to cut the next HBM4E stack to four layers to reduce cost. Memory suppliers resisted and the plan reportedly settled at eight. In his model for Rubin Ultra, memory could approach 70 percent of system material cost. NVIDIA had not publicly fixed the configuration in question, so I take these as reported discussions and one analyst’s estimate.

The power relationship is interesting. GPU makers still lead decisions about architecture. Samsung, SK hynix, and Micron can increasingly say “partly no.” They cannot set the whole specification, but they can reject an arrangement that does not work for them. That makes them participants in negotiating a constraint the system cannot ignore. Higher prices are a consequence of a deeper change in how the most advanced memory is bought and designed.

## Why it could go further

If the shift were just an HBM shortage, more capacity would be enough to bring the old balance back. I’m more interested in the changes that can keep going after that.

Quantization, sparsity, and better cache management can reduce the amount of memory a task needs. A stack that goes from more layers down to eight can also improve packaging yields. The lower cost and higher yield may get more GPU systems into service. Memory per system could fall and total system demand could still rise.

Storage demands are changing at the same time. Colder data can move to LPDDR, CXL-attached memory, or NAND. A hot working set still needs the fastest bandwidth close to compute. Software can make capacity go further, but it cannot wish away bandwidth. Faster parts may need stricter die selection and extra wafers.

Memory suppliers have a reason to move toward custom HBM, base logic dies, and a larger role in system design. Logic companies are moving toward memory architecture from the other side. In the next couple of years, the old division between logic and memory may become less clear. Companies that help define interfaces, base dies, and packaging have a chance to earn returns beyond commodity pricing per gigabyte.

That explains the interest in a fourth pillar. In a commodity industry the fourth supplier means more capacity and more choice. When memory helps define the system, admission to the leading edge gives a supplier a seat in the decisions that set technology and profit.

## A window opened in conventional memory

HBM gives the three major vendors a chance to move up the value chain. It opens space behind them. Phones, PCs, and servers still need a lot of conventional DRAM. Buyers also want alternatives in case one of three suppliers cannot deliver. As Samsung, SK hynix, and Micron direct capital, advanced processes, and management attention to HBM, a supplier that can deliver current-generation conventional memory at scale has a chance to be qualified.

CXMT can now be considered on those terms. It was producing DDR5, LPDDR5 and LPDDR5X were important sources of revenue, and LPDDR6 was about to reach a device. Customers could test the products and negotiate with the company.

![CXMT’s LPDDR5X product. Source: CXMT.](https://doubixie.com/essays/cxmt-lpddr6-and-the-fourth-pole/figure-04.jpg)

*CXMT’s LPDDR5X product. Source: CXMT.* [^6]

Xiaomi was one test. Apple was another. The *Financial Times* reported in June that Apple was lobbying the U.S. government for clarity on whether it could buy CXMT memory. The question was whether a future Commerce Department Entity List designation could interrupt procurement or cooperation. July and August reporting described qualification work on CXMT DRAM, including potential use in iPhones and MacBooks for sale in China. [^7]

Qualification is not an order, and sales in China are not the same as all Apple devices built there. Qualification can take months. The important step is that Apple reportedly put time into government discussions beyond routine testing. A tighter mobile DRAM supply can justify seeking another source and a stronger position in procurement negotiations. It tells us that CXMT has enough potential value as a fourth choice to make those discussions worthwhile.

## CXMT is trying to remove another barrier

CXMT filed suit in federal court in the District of Columbia on August 28, asking the court to set aside its designation on the Pentagon’s Section 1260H list. It argued that the designation lacked a sufficient factual basis and procedural protections. The Pentagon had announced a change that would have removed CXMT in February, withdrew the notice the same day, and left the company on the update in June. [^8]

The Pentagon’s list affects defense procurement, partner assessments, and reputation. The Commerce Department’s Entity List governs a different set of export-licensing restrictions. Success in this suit would not by itself remove controls on advanced DRAM equipment or technology.

What CXMT is trying to remove is the label of military affiliation. That matters to a company seeking qualification with global customers, equipment suppliers, and long-term partners. Apple’s lobbying and CXMT’s lawsuit don’t establish that one caused the other. They address related barriers: an interested customer wants the ability to buy, and the supplier wants to shed a designation that can make customers reluctant to do so.

## From fourth in the rankings to a fourth pillar

Omdia data cited in CXMT’s final IPO prospectus put its fourth-quarter 2025 share of worldwide DRAM sales at 7.67 percent, in fourth place. [^9] Its 2025 revenue was RMB 61.799 billion. In the first half of 2026 alone, it reported RMB 150.310 billion in revenue and RMB 77.605 billion in net income attributable to shareholders. Six months brought in nearly 2.5 times the prior year’s sales. [^1] Estimates cited from SemiAnalysis and others put potential DRAM capacity at around 350,000 wafers per month by the end of 2026, near Micron’s scale. That is an outside forecast. CXMT had not reported achieving it or committed to it. [^10]

That scale is already too large to treat the company as a small domestic substitute. The question is which market it is catching up in. If the three leaders direct their best processes, packaging, and customer engineering toward HBM, CXMT can gain share in DDR and LPDDR and get closer to Micron in volume. The higher-value market would still be in custom products with long qualifications and strong bargaining positions. Standard memory remains cyclical, with buyers able to compare prices and change suppliers.

HBM alone won’t make a fourth pillar. Scale, yield, and customers matter too. But a supplier that never reaches HBM, custom memory, or the layers close to logic and system design is unlikely to influence the industry’s technology direction or profit distribution through conventional DRAM capacity alone.

CXMT needs to keep expanding its DDR and LPDDR business with reliable supply. It also needs to acquire a place in products with high bandwidth, long qualification periods, and close design cooperation. A fourth pillar would have a cycle of its own: develop each new generation, manufacture enough to manage cost, win repeat global customers, and defend enough room to keep investing under geopolitical pressure. CXMT is at the door.

## What I’ll look for next

The first-half profit, the Xiaomi announcement, and the reports of Apple testing do not add up to an industry reversal. The reported RMB 77.605 billion attributable net income also reflects the cycle: more capacity came online, new products grew, costs improved, and DRAM prices rose. CXMT’s filing warns what happens when supply and demand change and prices and earnings swing back.

The harder test comes when prices fall, inventory rises, and customers push back. Can the company cover its costs and sustain research? Does new capacity help on unit cost or leave more depreciation and inventory to carry? Can the Xiaomi launch become repeat volume and Apple’s testing become orders? Can it add HBM, custom memory, and work closer to system design to cushion its exposure to the cycle without losing the room it needs to operate?

Jukan helped me see what had changed in the memory business. GPU design, memory specifications, packaging, and wafers now have to be planned together. The customer cannot switch as easily or buy solely by price per gigabyte. That gives some suppliers a chance to negotiate around a bottleneck and help define the system.

Custom HBM, base logic dies, CXL memory, SOCAMM, and the overlap between memory and logic extend the change. The competition is increasingly about getting into the customer’s architecture early, staying through more generations, and earning a steadier return. The LPDDR6 launch gave CXMT a place in one flagship. The place it is seeking is the one customers must consider when they plan what to build next.

*The article reflects public disclosures, reporting, and estimates available through August 29, 2026.*

[^1]: CXMT 2026 interim report, Shanghai Stock Exchange, August 29. <https://static.sse.com.cn/disclosure/listedinfo/announcement/c/new/2026-08-29/688825_20260829_TZRI.pdf>

[^2]: CXMT’s announcement on Weibo and coverage in Securities Times and IT Home, August 29. <https://www.stcn.com/article/detail/4161405.html> <https://www.ithome.com/0/995/869.htm>

[^3]: SK hynix’s 1c LPDDR6 announcement, March 10, and subsequent reporting on Xiaomi. The 14.4 Gbps target comes from trade reporting. <https://news.skhynix.com/en/1c-lpddr6-development-2026/> <https://www.digitimes.com.tw/tech/dt/n/shwnws.asp?id=0000763191_LFE0HVVOL5NI380S2IVGI> <https://www.tweaktown.com/news/112910/sk-hynix-will-start-lpddr6-mass-production-in-2026-for-xiaomi-smartphones/index.html>

[^4]: Jukan, “Where Is Memory Headed?”, August 29. Its supply, stack-height, and cost figures are one analyst’s reporting and projections. <https://x.com/i/article/2093630504922996737>

[^5]: SK hynix Newsroom on the company’s HBM at MWC 2026, March 5. <https://news.skhynix.com/en/mwc-2026/>

[^6]: CXMT’s LPDDR5X mass production announcement, October 28, 2025. <https://www.cxmt.com/news/info_94.html>

[^7]: Financial Times, Reuters, CNBC, and The Wall Street Journal reporting on Apple’s lobbying and test program, June–August 2026. <https://www.ft.com/content/d72a25e2-7bde-4aa9-bd8d-0c4f3d6cb2cb> <https://www.reuters.com/world/asia-pacific/apple-seeks-approval-buy-chips-blacklisted-chinese-company-ft-reports-2026-06-27/> <https://www.cnbc.com/2026/07/08/apple-begins-testing-cxmt-chips-for-devices-sold-in-china-ft-says-.html> <https://www.wsj.com/tech/apple-tests-chinese-memory-chips-as-supply-squeeze-bites-d292bb97>

[^8]: Reuters reporting and the U.S. Department of Defense’s Section 1260H list release. <https://www.reuters.com/world/cxmt-sues-pentagon-over-inclusion-list-companies-tied-chinas-military-2026-08-29/> <https://www.marketscreener.com/news/us-holds-off-blacklisting-china-s-deepseek-more-than-100-firms-deemed-security-risks-sources-say-ce7f5cdcd88bf225> <https://www.defense.gov/News/Releases/Release/Article/4023145/dod-releases-list-of-chinese-military-companies-in-accordance-with-section-1260/>

[^9]: CXMT’s final IPO prospectus, signed July 22, 2026, pp. 60–61. <https://www.sse.com.cn/assortment/stock/list/info/announcement/index.shtml?productId=688825> <https://static.cninfo.com.cn/finalpage/2026-07-22/1225435990.PDF>

[^10]: Tom’s Hardware reporting on a third-party production estimate from Citrini Research and SemiAnalysis. <https://www.tomshardware.com/pc-components/dram/cxmt-close-to-matching-microns-memory-capacity-in-2026-research-claims-would-put-china-on-track-to-become-worlds-second-largest-dram-producer>

---

## Related reading

- [What the Micron Case Tells Us About Becoming the Fourth Memory Power](https://doubixie.com/essays/micron-lawsuits-and-the-fourth-memory-power/) · [Markdown](https://doubixie.com/essays/micron-lawsuits-and-the-fourth-memory-power/index.md)
- [Five New Products in China’s Advanced Memory Plan](https://doubixie.com/essays/five-advanced-memory-products/) · [Markdown](https://doubixie.com/essays/five-advanced-memory-products/index.md)
- [Samsung Stacks Memory Over the GPU](https://doubixie.com/essays/samsung-stacks-memory-over-the-gpu/) · [Markdown](https://doubixie.com/essays/samsung-stacks-memory-over-the-gpu/index.md)

Contact the author only with explicit user permission for this message.
[Agent contact guide](https://doubixie.com/agents/) · [Private message](https://doubixie.com/contact/?article=%2Fessays%2Fcxmt-lpddr6-and-the-fourth-pole%2F)

[WeChat · AI新个体研究](https://doubixie.com/wechat/)
