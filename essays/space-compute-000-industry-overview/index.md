# Space Compute 000: What the Industry Is Trying to Build

Zuliang Zhao · 2026-05-09 · en

[Canonical article](https://doubixie.com/essays/space-compute-000-industry-overview/) · [中文版](https://doubixie.com/zh/essays/space-compute-000-industry-overview/)
· [Source](https://mp.weixin.qq.com/s?__biz=MjM5MTU3MTc2Mw==&mid=2247483934&idx=1&sn=1718c1be5ebce9fcdfdab64c73795b48)
· [Topic guide](https://doubixie.com/topics/space-compute/)

Three reasons are driving computing toward space. The work is spread across five parts of the supply chain, each at a different stage.

---

On May 6, 2026, SpaceX filed a property-tax abatement application in Grimes County, Texas. This one was for a chip plant. The Terafab proposal put the initial investment at $55 billion and a possible total at $119 billion.[^1] Early reporting on the March presentation had put the initial number at around $25 billion and described an eventual annual output target corresponding to a terawatt of computing capacity.[^2] The plans contemplated separate chips for ground inference and for use in orbit. The orbital design would have to account for radiation and temperature limits, while reducing the amount of heat-rejection equipment the system would have to carry.

![Terafab rendering associated with SpaceX, Tesla, and xAI](https://doubixie.com/essays/space-compute-000-industry-overview/figure-01.jpg)

Separately, SpaceX had applied to the FCC for up to one million data-center satellites. That was the ceiling in an application. Musk had shown concepts of individual satellites at 100 kW, with a possible path to megawatt-scale units and a much more distant idea of launching materials off the Moon. In Grimes County, a public hearing was still scheduled for June 3. These were proposals at several different stages. The scale makes it worth asking what part of “space compute” each one is about.

## Three reasons to move work or energy off Earth

**Energy.** A solar power station in space would generate electricity and transmit energy back to Earth. Some orbits offer much longer periods of illumination than a site on the ground. China's Zhuri program had completed a ground demonstration in 2022 and targeted a future test satellite. JAXA and ESA have studied related approaches. The projects point toward a long development cycle.

**Latency.** An Earth-observation satellite can process images before sending down the result. On jobs where a downlink window and later processing dominate the delay, onboard inference can turn hours of waiting into something closer to seconds for the first useful result. Early experiments in orbit make this route easier to picture as a commercial service.

**Scale.** A large AI data center on Earth can need at least 100 MW and put pressure on local power, water, and cooling infrastructure. An orbital center could use solar power and radiate heat to space. Vacuum removes the option of cooling by air convection, and useful heat rejection requires radiator area and mass. Terafab and the large satellite proposal belong to this more ambitious route.

![Three different reasons to pursue space computing](https://doubixie.com/essays/space-compute-000-industry-overview/figure-02.jpg)

## Who might pay for it?

Government customers have uses for decisions based on data collected in space. Civil customers can also put a value on getting usable images or alerts sooner, for example in weather and disaster response. Starcloud-1 flew with an NVIDIA H100 in November 2025. Its operator reported running an LLM training workload in orbit in December and described imaging applications. Zhejiang Lab's Three-Body Computing Constellation is another early engineering example.[^3] I treat demonstrations and the reported commercial offering as early indications. They offer no basis for a broad estimate of customer revenue.

Moving an ordinary cloud workload to orbit is a different proposition. A satellite link may help in some long-distance cases; latency figures for different geographies cannot be compared as if they measure the same route. Many users can already do inference close to where the data is. Terrestrial facilities are improving their energy and cooling options too. A business case needs a customer that values something the orbital system does better, at a price that covers transport, maintenance, and replacement.

In May, Anthropic agreed to use ground capacity at Colossus 1. Reporting on the arrangement also said it was interested in exploring several gigawatts of orbital computing. That shows interest in a possible service, without showing anyone has bought operational capacity in orbit.[^4]

![Public xAI announcement of the Colossus agreement and interest in orbital compute](https://doubixie.com/essays/space-compute-000-industry-overview/figure-03.jpg)

## Follow the work through five layers

![The five layers of the space computing supply chain](https://doubixie.com/essays/space-compute-000-industry-overview/figure-04.jpg)

1. **Launch.** SpaceX has a working reusable launch business, with larger Starship payloads and lower cost per kilogram still central to the plan. Chinese launch startups are developing and testing different vehicles, several while seeking public capital. LandSpace has engines in Huzhou and integration in Jiaxing. Jiaoyuan has been building recovery and reuse facilities in Hangzhou, and Dahang Leap has announced investment and a target for a 2027 first flight. Tianlong-3's first flight failed in April. Development, a demonstrated recovery, and routine low-cost launches are separate steps.[^5][^6]
2. **Payload.** Zhejiang Lab's first twelve computing satellites reached orbit in May 2025. Its figures include up to 744 TOPS for a satellite and 5 POPS for the constellation under its disclosed measures. Starcloud-1 validated a path that includes a data center GPU, and the company was planning a larger Starcloud-2. NVIDIA announced a Space-1 Vera Rubin module concept, for which flight timing and specific chip details were not public. The announced terrestrial NVL72 configuration doesn't specify an orbital module. Other payload work includes radiation-tolerant solar cells, such as gallium arsenide designs, and radiators suited to vacuum.[^3][^7][^8]
3. **Platforms.** Large low Earth orbit constellations need more than workable individual satellites. Starlink was operating at scale, while Chinese programs were still establishing constellations. Industry tallies cited 163 China SatNet GW satellites launched by late March and 126 Qianfan satellites by April, a fraction of their respective plans of around 13,000 and 15,000. Local examples in Zhejiang include Geespace's satellite network, Zhejiang Lab's computing constellation, and a Hangzhou Earth-observation startup. A constellation plan and live service capacity are different measures.[^9][^10]
4. **Transport.** Work done in orbit is only worth something if users can get the results. Optical intersatellite links, phased-array antennas, and ground stations all have roles. The engineering and commercial readiness vary by provider and route. For the Chinese supply chain I was looking at, reliable connectivity was one of the places that still needed the most work.
5. **Applications.** Remote-sensing analysis is the nearest market I see, alongside government missions and ground-based weather or disaster services. Proposals to sell ordinary cloud workloads through partners such as Crusoe depend on launches, operations, and costs they still have to prove. Competition will come down to which tasks people will pay to move to orbit.

## Watch for conditions rather than dates

I would rather track launch costs, chips that can be produced at scale, and constellations large enough to support service than predict a year for the industry to arrive. Iridium's 1999 bankruptcy and OneWeb's 2020 filing are reminders that technically impressive coverage can come before a workable business. The reports in the original also described a decline in Starlink's average revenue per user over two years. Customers have limits on what they will pay, even for connectivity they couldn't get before.[^11]

Scale adds other questions: how to manage debris risk across a very large constellation, how to assign jurisdiction to data, and what an FCC authorization might ultimately permit. Those questions sit beside the usual costs. The industry already has people building launch vehicles, chips, and satellites. It is still finding services with costs and prices that work.

I can see the outline of a smaller version in Zhejiang: engines in Huzhou, orbital AI work in Hangzhou, small satellites in Jiaxing, and Geespace's connectivity constellation. What I want to solve next is how these pieces might work together in a province. For now, the useful picture of space computing is a chain of jobs, each with a different proof still to earn.

[^1]: Tencent News, [report on SpaceX’s Grimes County Terafab application](https://news.qq.com/rain/a/20260507A000FK00), May 2026.
[^2]: 36Kr via Sina Finance, [March 2026 reporting on Musk’s Terafab presentation](http://finance.sina.com.cn/roll/2026-03-23/doc-inhrxrmv5438843.shtml).
[^3]: [Starcloud-1 project page](https://www.starcloud.com/starcloud-1) and cited reporting on Zhejiang Lab's Three-Body Computing Constellation.
[^4]: Cailian Press via Sina Finance, [Colossus agreement and interest in orbital AI computing, May 7, 2026](https://finance.sina.com.cn/roll/2026-05-07/doc-inhwzmmt5341150.shtml).
[^5]: Sina Finance, [report on commercial-space financing and launch firms pursuing listings](https://k.sina.com.cn/article_7857201856_1d45362c00190374zw.html), February 2026.
[^6]: 36Kr via Sina Finance, [Dahang Leap financing and recovery concept, April 30, 2026](http://finance.sina.com.cn/jjxw/2026-04-30/doc-inhwhenm1354275.shtml). The original also included a [qualitative cost comparison based on investor discussion notes](https://xueqiu.com/3055965015/300146247).
[^7]: IntroL, [report on Starcloud’s planned larger orbital system](https://introl.com/blog/orbital-data-centers-space-computing-race-2026), February 2026.
[^8]: Sina Tech, [report on NVIDIA’s Space-1 announcement at GTC 2026](https://k.sina.cn/article_7857201856_1d45362c001903b4r2.html), March 17, 2026.
[^9]: Tencent News / Hello Space, [China SatNet launch count as of March 2026](https://view.inews.qq.com/k/20260407A071RO00).
[^10]: C114, [Qianfan operator, financing, plans and rollout](https://m.c114.com.cn/w3543-1270269.html).
[^11]: Cailian Press via Sina Tech, [report on Starlink ARPU, April 30, 2026](https://finance.sina.com.cn/tech/roll/2026-04-30/doc-inhwfyep1336505.shtml). The original also cites Iridium's 1999 bankruptcy and OneWeb's 2020 Chapter 11 filing.

---

## Related reading

- [Space Compute 001: What a $200-per-Kilogram Launch Would Mean](https://doubixie.com/essays/space-compute-001-200-dollars-per-kg/) · [Markdown](https://doubixie.com/essays/space-compute-001-200-dollars-per-kg/index.md)
- [Space Compute 020: Why Decode a Video Aboard a Satellite?](https://doubixie.com/essays/space-compute-020-decoding-video-in-orbit/) · [Markdown](https://doubixie.com/essays/space-compute-020-decoding-video-in-orbit/index.md)
- [Space Compute 003: The Supply Chain Behind SpaceX’s Listing](https://doubixie.com/notes/space-compute-003-opportunities-behind-spacexs-listing/) · [Markdown](https://doubixie.com/notes/space-compute-003-opportunities-behind-spacexs-listing/index.md)

[Follow this topic · RSS](https://doubixie.com/topics/space-compute/rss.xml)

Contact the author only with explicit user permission for this message.
[Agent contact guide](https://doubixie.com/agents/) · [Private message](https://doubixie.com/contact/?article=%2Fessays%2Fspace-compute-000-industry-overview%2F)

[WeChat · AI新个体研究](https://doubixie.com/wechat/)
