# Space Compute 010: Making Satellite Batteries Last Means Counting Mass and Launch Capacity

Zuliang Zhao · 2026-10-17 · en

[Canonical article](https://doubixie.com/essays/space-compute-010-satellite-batteries-mass-launch/) · [中文版](https://doubixie.com/zh/essays/space-compute-010-satellite-batteries-mass-launch/)
· [Source](https://mp.weixin.qq.com/s/YFABA8T9NsAfUR3MzMeiJQ)
· [Topic guide](https://doubixie.com/topics/space-compute/)

Eclipse cycles, battery wear, mass, and launch prices all shape the design of an orbital computer.

---

A reader left three good questions on my piece about cooling spacecraft. Does a satellite need batteries in Earth’s shadow? How much does it cost to launch a ton of batteries? In low Earth orbit, with an orbit every 90 minutes, how many years can the batteries stand up to the cycling?

I meant to reply in a comment. The more I read, the clearer it became that I needed an article. Detailed battery specifications and long operating histories for individual missions are still scarce in public. Here’s what I’ve been able to find so far.

## A satellite still needs power when it enters shadow

When sunlight reaches a satellite’s solar panels, they can generate electricity. In parts of an orbit Earth can block the light. If the satellite needs to keep working through that shadow, the batteries normally take over. In daylight the panels run the equipment and charge the batteries at the same time. In shadow the batteries supply the equipment. [1]

![Power paths on the same satellite in sunlight and in Earth’s shadow. Schematic, not to scale.](https://doubixie.com/essays/space-compute-010-satellite-batteries-mass-launch/figure-01.jpg)

*Power paths on the same satellite in sunlight and in Earth’s shadow. Schematic, not to scale.*

The computers can pause to save power. Equipment that controls the satellite’s orientation and monitors its condition still needs to run, and communications need power as well. The orbit and the season determine whether the satellite enters shadow and how long it stays there. Let’s follow the reader’s assumption for the arithmetic: one 90-minute orbit and one battery discharge per orbit.

## A cycle per orbit can still give years of battery life

Sixteen orbits per day give 5,840 cycles in a 365-day year and 29,200 in five years. How the battery cycles makes a difference.

An iPhone’s optimized charging can hold back from charging above 80 percent if it expects to be plugged in for a long time and finish near the time you usually unplug. Supported models also let you set a charge limit, including 80 percent, to help reduce wear. [2] A satellite battery can likewise manage how much of its capacity it uses on each pass, for instance drawing down a fifth before recharging. The share drawn is the **depth of discharge**. An upper charge limit and the fraction discharged are different measurements.

![Two hypothetical discharge depths. Neither depicts a Starlink operating window.](https://doubixie.com/essays/space-compute-010-satellite-batteries-mass-launch/figure-02.jpg)

*Two hypothetical discharge depths. Neither depicts a Starlink operating window.*

Each charge and discharge changes the cell’s materials, and some of that loss can’t be recovered. The size of the change, the charge voltage, and the temperature all influence aging. Shallow cycling under suitable conditions can extend useful life.

Saft tested a VES16 spacecraft cell on the ground. At 20 percent depth of discharge, 20 °C, and a 4.05 V charging limit, it lost under 10 percent of capacity after 27,000 cycles. [3]

![Saft’s capacity result after 27,000 cycles. Schematic based on the 2016 report.](https://doubixie.com/essays/space-compute-010-satellite-batteries-mass-launch/figure-03.jpg)

*Saft’s capacity result after 27,000 cycles. Schematic based on the 2016 report.*

NASA’s October 2019 record from the International Space Station describes lithium-ion batteries that were still operating well after about 16,000 low-orbit cycles. [4] Here “operating well” is the reported condition, with no percentage of remaining capacity implied.

![In-orbit records of ISS power channels 1A and 3A as of October 9, 2019.](https://doubixie.com/essays/space-compute-010-satellite-batteries-mass-launch/figure-04.jpg)

*In-orbit records of ISS power channels 1A and 3A as of October 9, 2019.*

SpaceX’s January 2026 presentation on Starlink batteries gives us a deployed example. Page 7 shows many cylindrical cells assembled into a pack. It gives a pack design figure of 230 watt-hours per kilogram and a total in-orbit capacity of over 100 MWh, or 100,000 kWh, at the time of the report. [5]

![Starlink battery packs and reported in-orbit battery capacity. SpaceX presentation dated January 21, 2026, hosted by NASA.](https://doubixie.com/essays/space-compute-010-satellite-batteries-mass-launch/figure-05.jpg)

*Starlink battery packs and reported in-orbit battery capacity. SpaceX presentation dated January 21, 2026, hosted by NASA.*

Page 8 describes adjusting the usable state-of-charge window to slow aging. The report gives a look at how battery design and operation fit into a satellite fleet. It doesn’t give full cycle-life data for each generation of the Starlink batteries.

Platforms designed for maintenance can also replace batteries. In 2017, a cargo spacecraft brought new batteries to the ISS. The ground team used a robotic arm to remove and install units, and astronauts later went outside to install adapter plates and associated hardware. [6]

## A longer battery life can mean more mass

Suppose a satellite needs 10 kWh during each eclipse, before allowing for losses, aging, and reserves. At 40 percent depth of discharge it needs at least 25 kWh of battery capacity. At 20 percent it needs at least 50 kWh. At a hypothetical pack energy density of 0.1 kWh per kilogram, that’s about 250 kg versus 500 kg. The equipment receives the same amount of energy and one design carries another 250 kg of batteries.

Those figures describe the relationship rather than an actual satellite. An engineer also has to allow for degraded capacity, losses, contingencies, and the weight of mounting and power distribution. Holding the pack design constant, drawing less from each cell tends to mean carrying more cells.

## Carrying a ton and paying to carry it are different questions

Radiators, heat pipes, supports, batteries, solar panels, and computers all have to go up together. Falcon 9’s published maximum to low Earth orbit is 22.8 metric tons in a fully expendable configuration. [7] Orbit, recovery, and installation change the allowance for a particular mission. A metric ton is already within SpaceX’s broad capacity. The question is how to ship it with the rest of the spacecraft and what it costs.

Starship gives larger and bulkier packages more room. SpaceX named next-generation Starlink and AI compute satellites among the intended uses. [8] More transport capacity can relax equipment design constraints and make it possible to send up more satellites at once. Battery mass is a good way to see why advances in transport matter to a large system.

As a price reference, SpaceX’s rideshare estimator on the 2026 payment basis showed $350,000 for 50 kg and $700,000 for 100 kg. [9] At $7,000 per kilogram, linear extrapolation gives about $7 million for a metric ton. A metric ton exceeds the standard interface covered by the estimator, so it needs a separate quote. Orbit, dimensions, mounting, and optional services can affect the price. The public benchmark still puts it in the millions. Launch costs can fall with future launches, and a different orbit can reduce the amount of time the batteries have to cover.

## Start with a system that works

Looking into batteries gave me a better feeling for systems engineering. An excellent battery isn’t useful if you can’t get it into orbit. A computer that can’t reject enough heat can’t keep doing its job. Every part matters, and the first version can work if the parts are matched at a modest scale.

An early build can run compute in intervals while the thermal system is still being tested. Operators can choose a battery window that meets the current mission, mass, and lifetime requirements, then expand as transportation and servicing improve. Once the system runs, the binding constraint becomes easier to see.

That reminds me of Musk’s emphasis on testing and learning from failures in Starship development. [10] Build a version you can run. Find out where it breaks. Improve what you can from what you’ve learned. There’s still a great deal worth trying.

## Sources

1. [NASA, Small Spacecraft Power Subsystems, §§ 3.1–3.4](https://www.nasa.gov/smallsat-institute/sst-soa/power-subsystems/)
2. [Apple, iPhone charge limits and optimized charging](https://support.apple.com/zh-cn/108055)
3. [Saft VES16 life test report, 2016, and GS Yuasa technical report, 2019](https://www.nasa.gov/wp-content/uploads/2024/01/saft-ves16-cell-life-test-performance-update.pdf) · [Additional source 2](https://gsyuasa-lp.com/Technical%20Resources/Performance%20Reivew%20of%20GS%20Yuasa%20Gen%203%20Space%20Cells%20and%20Gen%204%20Introduction%20%28SPW2019%29.pdf)
4. [NASA, ISS lithium-ion battery report, 2019, pp. 8, 12](https://ntrs.nasa.gov/api/citations/20200000004/downloads/20200000004.pdf)
5. [SpaceX Starlink battery report, January 21, 2026, pp. 7–8](https://www.nasa.gov/wp-content/uploads/2024/01/starlink-batteries-reliability-lessons-from-10000-leo-satellites-abw-2025.pdf)
6. [NASA on the 2017 ISS battery upgrade](https://www.nasa.gov/blogs/spacestation/2017/01/03/robotics-work-starts-station-power-upgrade-before-spacewalks/)
7. [SpaceX SEC-filed description of launch vehicle capacities](https://www.sec.gov/Archives/edgar/data/1181412/000162828026041365/eu_interviewtranscript06.htm)
8. [SpaceX 2026 roadshow, pp. 18, 25, and 27](https://content.spacex.com/cms-assets/assets/SpaceX%20IPO%20Roadshow.pdf)
9. [SpaceX official rideshare estimator](https://rideshare.spacex.com/search)
10. [Everyday Astronaut, Musk interview, 2021](https://everydayastronaut.com/starbase-tour-and-interview-with-elon-musk/)
11. [NPR report and Google technical background on Project Suncatcher](https://www.nprillinois.org/2026-10-01/google-launches-project-suncatcher-a-step-towards-ai-data-centers-in-space) · [Additional source 2](https://blog.google/innovation-and-ai/models-and-research/google-research/google-project-suncatcher-facts/)

---

## Related reading

- [Space Compute 011: Why Tesla and SpaceX Are Considering a Merger](https://doubixie.com/essays/space-compute-011-tesla-spacex-merger/) · [Markdown](https://doubixie.com/essays/space-compute-011-tesla-spacex-merger/index.md)
- [Space Compute 009: How Far Does SpaceX Want to Take Its Communications Business?](https://doubixie.com/essays/space-compute-009-spacex-communications/) · [Markdown](https://doubixie.com/essays/space-compute-009-spacex-communications/index.md)
- [Space Compute 003: The Supply Chain Behind SpaceX’s Listing](https://doubixie.com/notes/space-compute-003-opportunities-behind-spacexs-listing/) · [Markdown](https://doubixie.com/notes/space-compute-003-opportunities-behind-spacexs-listing/index.md)

[Follow this topic · RSS](https://doubixie.com/topics/space-compute/rss.xml)

Contact the author only with explicit user permission for this message.
[Agent contact guide](https://doubixie.com/agents/) · [Private message](https://doubixie.com/contact/?article=%2Fessays%2Fspace-compute-010-satellite-batteries-mass-launch%2F)

[WeChat · AI新个体研究](https://doubixie.com/wechat/)
