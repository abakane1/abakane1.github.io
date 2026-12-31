# Space Compute 007: Why Starship Reaching Orbit Matters

Zuliang Zhao · 2026-09-22 · en

[Canonical article](https://doubixie.com/essays/space-compute-007-why-starship-reaching-orbit-matters/) · [中文版](https://doubixie.com/zh/essays/space-compute-007-why-starship-reaching-orbit-matters/)
· [Source](https://mp.weixin.qq.com/s?__biz=MjM5MTU3MTc2Mw==&mid=2247485650&idx=1&sn=e5e4bfa7f5b61c004f246c172d895f07)
· [Topic guide](https://doubixie.com/topics/space-compute/)

Starship’s orbital flight changes which payloads can get to space and what future infrastructure can be designed around.

---

Starship's fourteenth test flight was delayed again. As of September 19, SpaceX had moved its target from September 22 to no earlier than September 28, subject to regulatory approval.[^1] We've been putting satellites in orbit for a long time. Why am I watching this flight so closely?

The last flight ended with the ship floating in the Indian Ocean. SpaceX shared a picture of it there on July 29. The new flight is also supposed to end in the ocean. In between, the ship is meant to enter orbit, deploy satellites, and then relight its engines to return. Reaching space on a trajectory that comes back down and entering orbit are different things.

![Starship floating in the Indian Ocean following Flight 13](https://doubixie.com/essays/space-compute-007-why-starship-reaching-orbit-matters/figure-01.jpg)

*Source: SpaceX's July 29 post.*

## Enter orbit and come back safely

A ship must move sideways fast enough that Earth curves away underneath it while gravity keeps pulling it down. It is always falling and keeps missing the ground. Orbit is the starting point for testing longer stays, rendezvous, docking, and transferring propellant between vehicles.[^2]

![Diagram of orbit as continuous free fall](https://doubixie.com/essays/space-compute-007-why-starship-reaching-orbit-matters/figure-02.gif)

*Animation from SpaceX's explanation. Not to scale and omits air resistance.*

Previous Starship tests used a trajectory that would bring the ship back toward a designated area even if it lost control. SpaceX calls that passive safety. This flight starts on the same type of path. Controllers are supposed to check that the hardware needed for a later deorbit burn has enough redundancy before clearing the ship to fire its engines again and enter orbit. If the checks fail, it can return on the original path.[^1] A ship this large cannot be treated as something that will just burn up. For a reusable system, how it comes back matters to safety and to cost.

## A customer that needs repeat flights

Starlink already gives SpaceX a business that needs launches. Its connectivity segment, which includes Starlink and associated enterprise and government business, made $4.291 billion in revenue and $1.656 billion in operating profit in the second quarter of 2026. It had the highest operating profit of the company's three segments.[^3]

Flight 14 is meant to deploy 26 third-generation Starlink satellites. SpaceX says each adds 1 Tbps of communications capacity, for 26 Tbps in total, around ten times the capacity added by a Falcon 9 launch of V2 Minis. That compares the added network capacity. The satellites will have to raise their orbits and pass checks before serving customers.[^1] Starlink describes the new solar array as producing around twice as much power as the V2 array.[^4] More communications capacity requires more energy and different hardware.

![Concept rendering of a Starlink V3 satellite with its arrays deployed](https://doubixie.com/essays/space-compute-007-why-starship-reaching-orbit-matters/figure-03.webp)

*Illustration from Starlink.*

![Solar array for a third-generation Starlink satellite](https://doubixie.com/essays/space-compute-007-why-starship-reaching-orbit-matters/figure-04.webp)

*Source: Starlink. The stated doubling refers to generating capacity.*

Starship is meant to deliver payloads for a working business as well as test the vehicle itself. The need doesn't stop at 26 satellites. A steady supply of missions gives SpaceX a chance to expose problems in flight, make a change, and find out on the next mission whether it helped. As I've written about [Zhuque-3 and launch demand](https://mp.weixin.qq.com/s?__biz=MjM5MTU3MTc2Mw==&mid=2247485215&idx=1&sn=479249ca8d15446a7400376f5a502bfb&scene=21#wechat_redirect), having something to launch makes flight rate matter.

## What transport could cost

SpaceX wants to use both the booster and ship again, checking and fixing them between flights. Heavy payloads and fast turnaround are what could bring transport costs down over time.[^2]

SpaceX's prospectus cites a NASA estimate of about $2,700 per kilogram for the initial Falcon 9 in 2010. Starship's long-term goal is to cut a historical average of $18,500 per kilogram by more than 99%, implying less than $185 per kilogram.[^5] On 100 metric tons, the first rate works out to $270 million. At $185 it would be $18.5 million, under 7% as much and a difference of more than $250 million. It's a comparison of a historical baseline with a future target. A real result would depend on the payload, the number of flights from each vehicle, and the work it needs between them.

Musk said in July that the next flight might attempt a tower catch of the upper ship if a review didn't find issues.[^6] The published Flight 14 plan called for a splashdown. Catching, inspecting, and flying the ship again are still later steps. The point of this flight is to begin proving delivery into orbit and then build toward recovery, reuse, and a dependable schedule.

## The infrastructure that might use it

A space data center needs solar panels, radiators, communications gear, support structures, and eventually replacements as well as chips. Sustained transport affects how much equipment people can design for and how fast they can deploy it. When power, land, and water on Earth are tight, it's worth asking where the next increment of compute could go. Reaching orbit would move the question forward, with power, heat rejection, communications, and maintenance still to prove.

Come back to that ship at sea. This time, if things go to plan, the ship can return while the satellites it carried stay in orbit to work. Then there is the step of recovering the ship and putting it on another flight. I think getting one stage to work makes the next one more likely. As of writing, the September 28 window was 20:15–21:30 Beijing time and still subject to approval. I hope the flight succeeds.

[^1]: SpaceX, [Starship Flight 14 mission page](https://www.spacex.com/launches/starship-flight-14), and Space.com, [September 17 update on the schedule](https://www.space.com/space-exploration/launches-spacecraft/spacex-next-starship-launch-now-on-sept-28-for-1st-orbital-flight).
[^2]: SpaceX, [orbital flight explanation and Starship updates](https://www.spacex.com/updates#orbital-starship).
[^3]: SpaceX, [second-quarter earnings release, August 4, 2026](https://www.sec.gov/Archives/edgar/data/1181412/000162828026052515/earningsreleaseq22608042.htm).
[^4]: Starlink, [version 3 satellites](https://starlink.com/updates/starlink-version-3-satellites). Its general future target of 20 times as much capacity per launch is a separate comparison from the Flight 14 mission estimate.
[^5]: SpaceX, [European prospectus, June 5, 2026](https://content.spacex.com/cms-assets/FINAL_Documents%20and%20Updates/SpaceX%20-%20EU%20Prospectus%20%28Approved%20by%20Bafin%29%20-%20June%205%2C%202026.pdf), page 58.
[^6]: Elon Musk, [post on X, July 25, 2026](https://x.com/elonmusk/status/2080876967839031712).

---

## Related reading

- [Space Compute 008: Moving Heat Off the Chip Is Only Half the Job](https://doubixie.com/essays/space-compute-008-rejecting-heat-in-orbit/) · [Markdown](https://doubixie.com/essays/space-compute-008-rejecting-heat-in-orbit/index.md)
- [Space Compute 006: Why Pursue Orbital Data Centers If They Emit More Carbon?](https://doubixie.com/essays/space-compute-006-orbital-data-centers-carbon/) · [Markdown](https://doubixie.com/essays/space-compute-006-orbital-data-centers-carbon/index.md)
- [Space Compute 003: The Supply Chain Behind SpaceX’s Listing](https://doubixie.com/notes/space-compute-003-opportunities-behind-spacexs-listing/) · [Markdown](https://doubixie.com/notes/space-compute-003-opportunities-behind-spacexs-listing/index.md)

[Follow this topic · RSS](https://doubixie.com/topics/space-compute/rss.xml)

Contact the author only with explicit user permission for this message.
[Agent contact guide](https://doubixie.com/agents/) · [Private message](https://doubixie.com/contact/?article=%2Fessays%2Fspace-compute-007-why-starship-reaching-orbit-matters%2F)

[WeChat · AI新个体研究](https://doubixie.com/wechat/)
