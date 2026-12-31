# Space Compute 013: Chenguang-1 and the Ability to Choose

Zuliang Zhao · 2026-11-13 · en

[Canonical article](https://doubixie.com/essays/space-compute-013-chenguang-1/) · [中文版](https://doubixie.com/zh/essays/space-compute-013-chenguang-1/)
· [Source](https://mp.weixin.qq.com/s?__biz=MjM5MTU3MTc2Mw==&mid=2247485910&idx=1&sn=bf9119aceadd8c662d10e3acf599766a)
· [Topic guide](https://doubixie.com/topics/space-compute/)

Beijing’s test satellite connects component development, launch, and in-orbit jobs. That experience makes future choices more concrete.

---

On November 10, the Beijing Xingchen Future Space Technology Research Institute announced that the Chenguang-1 experimental satellite's in-orbit tests had recently passed an independent evaluation. The announcement described a 270-volt power bus, a domestically built ruggedized server, and a cooling design that pairs a liquid loop with a flexible graphene radiator.[^1]

![Announcement of Chenguang-1’s in-orbit test results](https://doubixie.com/essays/space-compute-013-chenguang-1/figure-01.png)

The announcement was short, but earlier disclosures fill in much of the picture. You can trace who organized the program, who built the power and cooling equipment, who integrated the satellite, and what ran once it reached orbit. Beijing's route into space computing is beginning to look like a real engineering program.

![Timeline of Chenguang-1 development and tests](https://doubixie.com/essays/space-compute-013-chenguang-1/figure-02.png)

*Compiled by the author from public disclosures. The lighter boxes indicate possible next engineering steps.*

## Give the teams a common job

The research institute was set up in 2024, followed by the creation of Orbit Chenguang. Together they brought research institutions and companies into a consortium for space data centers. In November 2025 the first 24 members signed an operating agreement. Chenguang-1 had completed product development by then and moved into final integration and testing.[^2]

Capital followed. In 2025 Shunho invested RMB 110 million for a stake in Orbit Chenguang. A subsequent funding round drew venture investors and Beijing industry funds. Beijing also organized work on specific system problems, including solar cells, radiation-resistant components, and spacecraft control.[^3] A shared task, teams capable of building it, and funding were coming together.

![Signing ceremony of the consortium](https://doubixie.com/essays/space-compute-013-chenguang-1/figure-03.jpg)

*The consortium signed its operating agreement on November 27, 2025. Source: Beijing International Science and Technology Innovation Center.*

## Turn research into hardware somebody can take delivery of

A server's power and cooling both have to be adapted to space. Guoke Huanyu was responsible for Chenguang-1's payload, integrated electronics, power, and fluid-loop cooling. A Fuzhou University team helped develop the high-voltage power module, built prototypes and ran environmental tests before delivering a unit that flew with the satellite.[^4]

The module converts high-voltage electricity aboard the spacecraft to the lower voltages its computers need. At that point the research had a defined engineering interface and a customer ready to integrate it.

![Prototype Chenguang-1 DC–DC converter](https://doubixie.com/essays/space-compute-013-chenguang-1/figure-04.png)

*Source: Fuzhou University, October 19, 2026.*

Guoke Huanyu was responsible for the relevant cooling systems, and the Beijing Graphene Institute developed the graphene-film radiator. A liquid loop carries heat from the server to the radiating surface so it can escape to space. The system disclosed in November can handle 6,000 watts of peak heat dissipation.[^1][^5]

## Put it together and fly it

The institute and Orbit Chenguang led the system design. Spacety built the spacecraft, which reached orbit on July 24, 2026.[^6] The ground tests could establish whether each team could make its equipment. A real flight put those components through the same test: how they worked together, whether they survived launch, and what happened once they began operating in orbit.

![Chenguang-1 launch](https://doubixie.com/essays/space-compute-013-chenguang-1/figure-05.jpg)

*The July 24, 2026 launch. Source: Spacety's July 28 announcement.*

## Run a job in space

The Huashan health-management module from Zhongke Tianta uses spacecraft telemetry to train models, forecast its condition, and detect anomalies aboard the satellite. I wondered whose health it was meant to monitor. The answer was the satellite's own.[^7]

The need is easy to see. As fleets grow, ground teams cannot keep adding people to check every telemetry stream. Onboard computing has to show that it can improve response times and lighten communications and operations work on tasks like this one.

![In-orbit trial of the Huashan satellite health-management module](https://doubixie.com/essays/space-compute-013-chenguang-1/figure-06.jpg)

*Image supplied by an interviewee. Source: China News Service, republished by the Chinese Academy of Sciences on August 26, 2026.*

Component delivery led to a launch, application tests, and now an assessment of the in-orbit results. The next questions are how reliably the system can provide useful computing, how it can work with more satellites, and how far those capabilities can be turned into services.

## Capability makes the choice possible

How large space data centers may become, and which jobs really belong in orbit, will depend on how the technology and costs change. You can make a better judgment once you can put the key pieces through their paces yourself.

Power, cooling, computing, and control each have their own research agenda. A common mission puts university teams in front of real operating conditions, requires companies to deliver integrated equipment, and shows engineers where the problems actually are. You only get those answers by building the hardware, flying it, and running a job.

One mission gives teams a chance to improve the product, accumulate experience, and make the next mission more reliable and efficient. It also makes future choices more concrete. If spacecraft operations are the best first application, do that work well. If the conditions for greater scale and more applications come together, move on with your own hardware, data, and operating experience to guide you.

To decide whether to build space data centers, you first need the capability to make the choice.

[^1]: Beijing Daily, [“Key technologies for Beijing's space data center pass in-orbit verification,” November 10, 2026](https://www.beijing.gov.cn/fuwu/lqfw/gggs/202611/t20261110_4940708.html).
[^2]: Beijing International Science and Technology Innovation Center, [space data center meeting and consortium operating agreement, November 28, 2025](https://www.ncsti.gov.cn/kjdt/xwjj/202511/t20251128_230415.html).
[^3]: [Shunho investment notice](https://static.cninfo.com.cn/finalpage/2026-01-14/1224931698.PDF), [Beijing call for research proposals](https://kw.beijing.gov.cn/zwgk/zcwj/202606/t20260611_4695801.html), and [Shanghai Securities News financing report](https://finance.eastmoney.com/a/202611103927594380.html).
[^4]: [Guoke Huanyu's account of core system development, July 25, 2026](https://www.ucas.com.cn/news/97), and [Fuzhou University's account of developing and delivering the power module, October 19, 2026](https://news.fzu.edu.cn/info/1011/126532.htm).
[^5]: Beijing Graphene Institute, [“Chenguang-1 flies with a graphene radiator,” July 24, 2026](https://www.bgi-graphene.com/article/644.html).
[^6]: Spacety, [Chenguang-1 launch announcement, July 28, 2026](https://cn.spacety.com/news/detail/63).
[^7]: China News Service, [in-orbit tests of the Huashan module, republished by the Chinese Academy of Sciences, August 26, 2026](https://www.cas.cn/cm/202608/t20260826_5119058.shtml).

---

## Related reading

- [Space Compute 014: How Should We Measure Compute in Orbit?](https://doubixie.com/essays/space-compute-014-measuring-compute/) · [Markdown](https://doubixie.com/essays/space-compute-014-measuring-compute/index.md)
- [Space Compute 012: What Changes When Space Compute Enters China’s National Plan?](https://doubixie.com/essays/space-compute-012-what-chinas-national-plan-changes/) · [Markdown](https://doubixie.com/essays/space-compute-012-what-chinas-national-plan-changes/index.md)
- [Space Compute 003: The Supply Chain Behind SpaceX’s Listing](https://doubixie.com/notes/space-compute-003-opportunities-behind-spacexs-listing/) · [Markdown](https://doubixie.com/notes/space-compute-003-opportunities-behind-spacexs-listing/index.md)

[Follow this topic · RSS](https://doubixie.com/topics/space-compute/rss.xml)

Contact the author only with explicit user permission for this message.
[Agent contact guide](https://doubixie.com/agents/) · [Private message](https://doubixie.com/contact/?article=%2Fessays%2Fspace-compute-013-chenguang-1%2F)

[WeChat · AI新个体研究](https://doubixie.com/wechat/)
