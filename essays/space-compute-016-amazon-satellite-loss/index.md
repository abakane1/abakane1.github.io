# Space Compute 016: What the Loss of 40 Amazon Satellites Means for Space Computing

Zuliang Zhao · 2026-11-18 · en

[Canonical article](https://doubixie.com/essays/space-compute-016-amazon-satellite-loss/) · [中文版](https://doubixie.com/zh/essays/space-compute-016-amazon-satellite-loss/)
· [Source](https://mp.weixin.qq.com/s?__biz=MjM5MTU3MTc2Mw==&mid=2247486003&idx=1&sn=250d502b9ba7dc4b4c7a73259c62b447)
· [Topic guide](https://doubixie.com/topics/space-compute/)

A Starship recovery and a failed Vulcan launch show why sustained orbital computing will depend on teams being able to recover and try again.

---

On November 14, local time, SpaceX's Starship upper stage returned from orbit and was caught by the launch tower's mechanical arms. It was hard to put into words what it felt like watching the spacecraft settle into the tower's “chopsticks.”[^1]

![Starship's upper stage approaching the tower](https://doubixie.com/essays/space-compute-016-amazon-satellite-loss/figure-01.jpg)

*November 14, 2026. Photo: Josh Dinner, Space.com.*

The next day, a launch ended very differently. A United Launch Alliance Vulcan carrying 40 Amazon Leo satellites encountered an anomaly roughly ten minutes into the flight. None of the 40 reached orbit, and all were lost.[^2][^3]

![Vulcan lifting off on the LV-01 mission](https://doubixie.com/essays/space-compute-016-amazon-satellite-loss/figure-02.jpg)

*November 15, 2026. Photo: Michael Cain, Spaceflight Now, as published by CBS.*

The two stories tell you more about commercial spaceflight together than either would alone. The industry has come a long way and can still take losses like this. I want space computing to succeed, but each concrete case I look at makes clearer how hard it will be to get there.

## Forty finished satellites

LV-01 was the first Vulcan launch for Amazon's Leo broadband constellation, and the first of 38 Vulcan missions under Amazon's agreement with ULA.[^4][^5] Before the flight, Amazon published a photo of the fairing carrying all 40 satellites being hoisted into place in the vertical integration facility.

![Fairing holding 40 Leo satellites being raised in Amazon's vertical integration facility](https://doubixie.com/essays/space-compute-016-amazon-satellite-loss/figure-03.jpg)

*Source: Amazon, November 9, 2026.*

Those satellites were already built, tested, transported, and prepared for launch. Many people's work and many components and manufacturing steps had come together on one rocket. Without reaching orbit, the investment in that batch could not produce the service it was intended to deliver.

ULA brought long experience. Boeing and Lockheed Martin established it as a joint venture in 2006. Spaceflight Now described the loss as the first complete mission failure since ULA was founded.[^3]

![Payload fairing bearing the Amazon and ULA logos](https://doubixie.com/essays/space-compute-016-amazon-satellite-loss/figure-04.jpg)

*Source: Amazon, November 9, 2026.*

This is a concrete example of the risks in the industry. You can do years of work and have equipment ready to deliver, and a problem in one critical step can still take away the intended use of a whole batch.

## Can you try again?

I was especially interested in Amazon's plans before the failure. On November 9 it said hundreds of Leo satellites were ready and waiting to launch. LV-02 was originally expected within weeks of LV-01. Its 38 Vulcan launches were to deploy more than 1,500 first-generation Leo satellites.[^4]

![Amazon Leo satellite manufacturing](https://doubixie.com/essays/space-compute-016-amazon-satellite-loss/figure-05.jpg)

*Source: Amazon's feature on its satellite factory.*[^6]

The factory and launch site were preparing a rhythm of continuous deployment. Successful batches would go into orbit one after another, broadening the network's coverage and capacity. Instead, the first Vulcan batch failed. ULA said it would investigate, take corrective action, and return to flight as soon as possible.[^3] The date Amazon had anticipated for the second flight became uncertain. When satellites arrive later than planned, so do the coverage and capacity they were expected to add.

![Vulcan body being moved to Amazon's dedicated vertical integration facility](https://doubixie.com/essays/space-compute-016-amazon-satellite-loss/figure-06.jpg)

*Source: Amazon, November 9, 2026.*

Amazon had also purchased launch services from Blue Origin, Arianespace, and SpaceX, alongside ULA.[^4] Options are valuable, but switching to a different rocket still means coordinating payload integration, mission preparation, and schedules again. While a company waits, it has to keep the team together, maintain equipment, and fund development. Some companies can absorb those costs for longer than others.

A failure can teach you something if you get a chance to apply it. Understanding what went wrong is one thing. Raising the money, keeping the people, and finding the time for another attempt are the harder part.

Even the successful Starship flight illustrates this. SpaceX had planned to catch both stages. It caught the upper stage but called off the Super Heavy catch and diverted the booster over water.[^1] After catching a stage it still has to inspect it, refurbish it, and fly it again to learn what turnaround and maintenance actually cost.[^7]

![Starship's upper stage decelerating on final approach](https://doubixie.com/essays/space-compute-016-amazon-satellite-loss/figure-07.jpg)

*Source: SpaceX via Space.com, November 14, 2026.*

A catch is filmed, cheered, and replayed. The industry also encompasses the engineers waiting on fixes and the teams trying to find the resources to keep working after a loss. Looking at both changes the way I think about its prospects.

## The long stretch from a compute payload to a service

Amazon's satellites had a clear job: build a broadband network in orbit for users on Earth. Even that deployment lost 40 satellites in one launch. Space computing faces the same sequence of manufacturing, testing, launch, and orbital operations. Then the computing service itself still has to prove it can work.

![Concept rendering of stacked Amazon Leo communications satellites in orbit](https://doubixie.com/essays/space-compute-016-amazon-satellite-loss/figure-08.jpg)

*Source: Amazon. Rendering.*

Chips, power, heat, and even the units we use to measure compute are linked once you put them on a real satellite. A larger compute payload needs more power and heat rejection. Larger support systems affect mass, deployment hardware, and the launch. NASA's spacecraft thermal-control material discusses power consumption, heat transfer, and heat rejection as part of one system.[^8]

![Early concept drawing showing power, computing and heat rejection systems](https://doubixie.com/essays/space-compute-016-amazon-satellite-loss/figure-09.jpg)

*Adapted for [Space Compute 014](https://mp.weixin.qq.com/s?__biz=MjM5MTU3MTc2Mw==&mid=2247485961&idx=1&sn=c877b121b22f91aa838a7901b1cb13a9&scene=21#wechat_redirect) from Light Reading. It shows an early concept.*

A facility intended to provide a lasting service needs all of these systems to work together. Then it needs users, a way to get data in and out, reliable task completion, and a price users will pay. Performance, energy, communications, operations, and cost all need to be tested against the same real jobs. One long-running problem can keep a sizable investment from becoming a business.

When I see proposals that lead with a satellite count or a compute total, I want to know how their backers plan to get there. What did the last experiment settle? What does the next one need to test? How many setbacks can the program survive? Commercial spaceflight makes the cost of this path visible. Each attempt should answer something useful and make the next one a little better, until the capability can be put to work reliably.

## Remember why the work is worth doing

I still look forward to seeing space computing develop. Some teams will make it through and some will put in years without seeing the result. A promising future does nothing to lighten the cost of a failure today.

When a field attracts attention, it draws resources. That is a good time to remember why we started and what problem we wanted to solve. I want the engineering to get better with each attempt and the computing in orbit to meet real needs. That's why I keep following it.

[^1]: Space.com, “SpaceX makes its first catch of a Starship upper stage,” November 14, 2026.
[^2]: Xinhua / People's Daily, “US Vulcan rocket fails to deliver Amazon satellites to their intended orbit,” November 16, 2026.
[^3]: Spaceflight Now, report on ULA's first complete mission failure and the loss of 40 Amazon Leo satellites, November 15, 2026.
[^4]: Amazon, LV-01 launch preview, November 9, 2026.
[^5]: United Launch Alliance, Vulcan Leo 1 mission overview.
[^6]: Amazon, feature on its Leo satellite factory.
[^7]: Space.com, “What's next after the successful catch on Starship's 15th test flight,” November 15, 2026.
[^8]: NASA, “Thermal Control,” State-of-the-Art of Small Spacecraft Technology.

---

## Related reading

- [Space Compute 017: Orbital Computing Gets a Storage Product Line](https://doubixie.com/essays/space-compute-017-storage-product-lines/) · [Markdown](https://doubixie.com/essays/space-compute-017-storage-product-lines/index.md)
- [Space Compute 015: Zhongke Tiansuan’s Route From Onboard Computers to a Platform](https://doubixie.com/essays/space-compute-015-zhongke-tiansuan/) · [Markdown](https://doubixie.com/essays/space-compute-015-zhongke-tiansuan/index.md)
- [Space Compute 003: The Supply Chain Behind SpaceX’s Listing](https://doubixie.com/notes/space-compute-003-opportunities-behind-spacexs-listing/) · [Markdown](https://doubixie.com/notes/space-compute-003-opportunities-behind-spacexs-listing/index.md)

[Follow this topic · RSS](https://doubixie.com/topics/space-compute/rss.xml)

Contact the author only with explicit user permission for this message.
[Agent contact guide](https://doubixie.com/agents/) · [Private message](https://doubixie.com/contact/?article=%2Fessays%2Fspace-compute-016-amazon-satellite-loss%2F)

[WeChat · AI新个体研究](https://doubixie.com/wechat/)
