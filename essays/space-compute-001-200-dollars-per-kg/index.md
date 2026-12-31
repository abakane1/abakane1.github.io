# Space Compute 001: What a $200-per-Kilogram Launch Would Mean

Zuliang Zhao · 2026-05-20 · en

[Canonical article](https://doubixie.com/essays/space-compute-001-200-dollars-per-kg/) · [中文版](https://doubixie.com/zh/essays/space-compute-001-200-dollars-per-kg/)
· [Source](https://mp.weixin.qq.com/s?__biz=MjM5MTU3MTc2Mw==&mid=2247484041&idx=1&sn=c6f25dbdd75d7d4f362c2febfec62b31)
· [Topic guide](https://doubixie.com/topics/space-compute/)

Google’s projected launch threshold looks different alongside China’s electricity costs, demand for flights, and orbital maintenance.

---

In May 2026, SpaceX was preparing for a Nasdaq listing under SPCX, as early as June 12. I wanted to work out what a kilogram of payload costs to put into orbit. The figures in the original range from $7,000 per kilogram on a rideshare price list and roughly $3,250 to a Falcon 9 customer to an estimated $630 of internal Falcon 9 cost. At the low end sit a $200 benchmark for space compute and Starship aspirations of $10–100. These figures describe prices, estimates, and targets. They are useful in different ways.

What could $200 per kilogram make possible? Would the calculation look the same for China?

## How $200 found its way into the calculation

A threshold from proposals for space solar power put a launch to geostationary transfer orbit at about $500 per kilogram. Falcon Heavy could carry around 40 percent as much to that orbit as to low Earth orbit. At 40 percent, $500 per kilogram to the transfer orbit corresponds to about $200 per kilogram to low Earth orbit. Google drew on that benchmark as a useful scale for its Suncatcher work. [1, 2]

The paper assumed that launch costs could reach that level by 2035. It compared an annualized cost of about $810 per kilowatt of space computing capacity in its constellation model with $570–3,000 per kilowatt a year of electricity for a U.S. terrestrial data center. This put them in the same broad range under the assumptions. [1]

The underlying learning curve used a drop of 20 percent in launch cost per kilogram for each doubling of cumulative launches. At a Starship cadence of 180 flights a year, the projection put costs below $200 by 2035. That outcome depends on the cadence, investment, and technical improvements continuing. [3, 4]

## The calculation changes in China

Large industrial customers near data centers in western China could pay RMB 0.26–0.36 per kWh, about $0.04 per kWh. The U.S. comparison used a range of $0.04–0.15 per kWh. On the same simplified basis, I estimated the annual comparison in China closer to $300–500 per kilowatt. An orbital service competing with inexpensive ground power would need a launch cost lower than $200. [5]

| Launch estimate in the original | RMB per kilogram |
| --- | ---: |
| Small solid-fuel launcher | 60,000–150,000 |
| Expendable Long March | 28,000–70,000 |
| Expendable commercial liquid-fuel launcher | 50,000–100,000 |
| Zhuque-3 target at 20 reuses | Under 20,000 |

At about $2,800 per kilogram, the last figure was roughly 14 times the $200 benchmark and was still a target. [6]

I see three separate reasons China could still work on this. First, access to frequencies and orbital space matters for a future constellation. ITU filings and deployment affect which uses can be coordinated later, and low Earth orbit has finite capacity. The original placed Starlink’s claimed or planned positions above 40,000. The point is to retain access to resources a future network could need. [7]

Second, demand can improve the economics of launch. At a few dozen flights a year, each vehicle can remain close to a custom job. With more than 160 annual launches at SpaceX’s scale, going to a production line becomes possible. Zhuque-3’s reuse target only matters if enough customers buy flights to spread out the cost. The original cited planned Chinese constellations of around 13,000 and 15,000 satellites as examples of demand that can create launch volume. Higher cadence helps make reuse practical, cuts costs, and opens more demand.

Third, orbit adds a separate line of resilience. Floods and cable failures can affect several assets on the ground at once. An orbital network connected by laser links can supply another way to move information, less exposed to some of the same failures. I see that as a strategic benefit alongside any cost advantage.

## The cost of maintenance is still open

Google describes its figures as proof points rather than a full economic analysis. Its simple comparison leaves out servicing and replacement. A proposed robotic Hubble repair carried estimates of around $2 billion. NASA’s inspector general projected $1.78 billion over the life of the OSAM-1 servicing project. On the ground, a fan can be switched out. In orbit, a failed component can mean an expensive intervention or abandoning the satellite. [8]

The pace of computing hardware is another consideration. The H100 was still new when B300 was already being deployed. Satellite life is often five to fifteen years, and the original cited roughly five years as a design life for Starlink. A forecast has to consider when it will make sense to replace hardware that can keep operating.

## What it means to build slightly ahead

China’s 15th Five-Year Plan calls for building some new infrastructure ahead of immediate need, including communications, compute, and satellite internet. I think space compute resembles high-speed transport supporting e-commerce: a capacity other activity can grow around. A move from $2,800 to $200 per kilogram would matter, but the more interesting goal is a system in which demand and improving launch economics support each other.

## Sources

1. [Google Research, “Towards a Future Space-Based, Highly Scalable AI Infrastructure System Design,” November 2025](https://arxiv.org/abs/2511.19468)
2. Space solar power benchmark from International Academy of Astronautics and NASA research, as discussed in the Google paper.
3. Google Research paper, § 4.2, SpaceX learning curve.
4. [NextBigFuture on Falcon 9 cost estimates, February 2026](https://www.nextbigfuture.com/2026/02/spacex-falcon-9-true-cost-to-launch-is-about-300-per-pound-which-is-25-of-selling-price-to-customers.html)
5. NDRC price monitoring data and [Xinhua on direct green power for Inner Mongolian data centers](http://www.news.cn/liangzi/20260413/4df92d13d0ec41f293bc05b599bf06d9/c.html).
6. [Cailian Press on Zhuque-3](https://www.cls.cn/detail/2223830) and [21st Century Business Herald on commercial launch manufacturing](https://www.21jingji.com/article/20260424/herald/10a7490dad37e4c8ed3e8e66cdeaa9e7.html).
7. [Science and Technology Daily on Chinese commercial launch and ITU filings](https://www.stdaily.com/web/gdxw/2026-01/14/content_461638.html)
8. [NASA Inspector General on orbital servicing](https://oig.nasa.gov/wp-content/uploads/2023/10/ig-24-002.pdf) and [The New York Times on Hubble servicing estimates](https://www.nytimes.com/2005/02/03/science/space/repair-costs-for-hubble-are-vexing-to-scientists.html).

---

## Related reading

- [Space Compute 002: What a $2 Trillion SpaceX Tells Us About Planning Projects](https://doubixie.com/essays/space-compute-002-planning-projects/) · [Markdown](https://doubixie.com/essays/space-compute-002-planning-projects/index.md)
- [Space Compute 000: What the Industry Is Trying to Build](https://doubixie.com/essays/space-compute-000-industry-overview/) · [Markdown](https://doubixie.com/essays/space-compute-000-industry-overview/index.md)
- [Space Compute 003: The Supply Chain Behind SpaceX’s Listing](https://doubixie.com/notes/space-compute-003-opportunities-behind-spacexs-listing/) · [Markdown](https://doubixie.com/notes/space-compute-003-opportunities-behind-spacexs-listing/index.md)

[Follow this topic · RSS](https://doubixie.com/topics/space-compute/rss.xml)

Contact the author only with explicit user permission for this message.
[Agent contact guide](https://doubixie.com/agents/) · [Private message](https://doubixie.com/contact/?article=%2Fessays%2Fspace-compute-001-200-dollars-per-kg%2F)

[WeChat · AI新个体研究](https://doubixie.com/wechat/)
