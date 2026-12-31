# Space Compute 009: How Far Does SpaceX Want to Take Its Communications Business?

Zuliang Zhao · 2026-10-16 · en

[Canonical article](https://doubixie.com/essays/space-compute-009-spacex-communications/) · [中文版](https://doubixie.com/zh/essays/space-compute-009-spacex-communications/)
· [Source](https://mp.weixin.qq.com/s/DJovzwkv66wNIsA_7ZF5qQ)
· [Topic guide](https://doubixie.com/topics/space-compute/)

From broadband terminals to direct-to-cell partnerships and spectrum deals, Starlink is moving toward a mobile network for everyday use.

---

SpaceX has another important business alongside launching rockets: Starlink, its satellite communications service. In its second-quarter 2026 filing, connectivity was the only one of its three segments to report an operating profit. [1] The business is easy to picture: launch satellites, connect them into a network, and charge customers to get online. During the war in Ukraine, the military, businesses, and civilians have used dedicated Starlink equipment to stay connected. [2]

A phone using Wi-Fi from a Starlink terminal and a phone talking directly to a Starlink satellite are doing two different things. That distinction helps explain what SpaceX is trying to build.

## How a phone gets online today

A standard Starlink broadband setup uses a flat outdoor antenna pointed at the sky. It exchanges signals with the satellites and passes its connection to a router. Phones and computers connect to the router over Wi-Fi. [3]

![The Starlink Standard equipment kit from the Starlink product specifications.](https://doubixie.com/essays/space-compute-009-spacex-communications/figure-01.jpg)

*The Starlink Standard equipment kit from the Starlink product specifications.*

You can use WeChat, browse, or watch a video as you would on other Wi-Fi. The device out in the open with its own antenna, power supply, and communications hardware is the one talking to the satellite. Could you leave that kit behind and still connect using the phone in your pocket?

![Broadband through a terminal and direct-to-cell service. Direct service depends on the satellite, handset, and available local service.](https://doubixie.com/essays/space-compute-009-spacex-communications/figure-02.jpg)

*Broadband through a terminal and direct-to-cell service. Direct service depends on the satellite, handset, and available local service.*

## SpaceX’s first route was through carriers

SpaceX and T-Mobile announced a partnership in August 2022. Their goal was to give people a way to reach someone from an ordinary handset outside cellular coverage. [4] Some Starlink satellites carry the equipment to act like a cell site in the sky. Direct-to-cell service has its own technical requirements, so this capability isn’t available on every existing Starlink satellite. [5]

A satellite that can talk to a phone still needs authorized radio spectrum. It works a bit like tuning a radio. Different channels use different ranges of frequencies. If everyone transmits on the same frequencies in the same place, they interfere with one another. A carrier needs permission to use named bands in a particular area.

Here SpaceX supplies the connection from orbit. T-Mobile makes its licensed spectrum available and brings that satellite connection into its existing mobile network.

![A simplified view of how SpaceX and T-Mobile divide the work.](https://doubixie.com/essays/space-compute-009-spacex-communications/figure-03.jpg)

*A simplified view of how SpaceX and T-Mobile divide the work.*

T-Mobile opened the service to the public in July 2025, initially focusing on messaging and related features and planning to expand the available applications. [6] The carrier partnership was a route that was already working. Then I saw two agreements that pointed to an additional route.

## Why acquire spectrum directly?

SpaceX can also obtain rights to use more bands itself. The EchoStar and Grain deals are agreements to acquire spectrum usage rights in specified areas.

EchoStar had invested in a terrestrial mobile network in the United States and held licenses it later decided to sell. It could use the proceeds to repay debt, fund operations, and develop other businesses. [7, 8] SpaceX wanted more spectrum for the next generation of direct-to-cell service. A deal signed in September 2025 and later expanded called for roughly $19.6 billion in consideration. [9]

![EchoStar’s proposed sale to SpaceX. The transaction was approved, with final transfer outstanding at the time of writing.](https://doubixie.com/essays/space-compute-009-spacex-communications/figure-04.jpg)

*EchoStar’s proposed sale to SpaceX. The transaction was approved, with final transfer outstanding at the time of writing.*

When many people send messages or use data at once, the network has to carry the traffic. More spectrum can give it room to do that. Actual capacity depends on the satellites and the rest of the network. Holding more rights also gives SpaceX more room to plan within its license conditions.

Grain is an investor in communications assets, including spectrum. It completed the purchase of an 800 MHz portfolio from T-Mobile in August 2026 and signed a sale agreement with SpaceX in October. [10, 11] The two have agreed to the deal. Approval and closing were still to come, and the price is undisclosed.

![T-Mobile’s completed transfer to Grain and Grain’s proposed resale to SpaceX.](https://doubixie.com/essays/space-compute-009-spacex-communications/figure-05.jpg)

*T-Mobile’s completed transfer to Grain and Grain’s proposed resale to SpaceX.*

Lower-frequency signals such as these generally travel farther and penetrate buildings more readily. SpaceX plans to use the portfolio in a combined satellite and terrestrial network to improve ordinary coverage, including indoors. That would require ground equipment. [12]

## The ambition is a day-to-day carrier

In its October 8, 2026 announcement, SpaceX said it wants Starlink Mobile to become a major U.S. carrier. [12] Think of a consumer service like China Mobile or China Telecom. Satellites would help extend the reach of the network. Ground equipment would help keep phones connected indoors and in everyday use. The application describes installation on towers and rooftops. [13]

![SpaceX’s proposed combination of satellite and ground service, shown schematically.](https://doubixie.com/essays/space-compute-009-spacex-communications/figure-06.jpg)

*SpaceX’s proposed combination of satellite and ground service, shown schematically.*

The same idea connects back to space compute. Moving the computer into orbit leaves the question of how data gets in and out. I call that the transport layer. Launch, satellites, spectrum, and customer service have to work together to make the communications business possible.

The agreements are one step. EchoStar’s deal received regulatory approval, but the target for the final transfer to SpaceX was November 2027. Grain’s deal still required approval, and the new network still had to be built. [11, 14] EchoStar signed a separate agreement that would let users of its Boost Mobile brand get access to next-generation Starlink direct-to-cell service. A seller can also stay a partner. [8]

## Start with the problem and keep going

Starlink is already a business that earns money at the segment operating level. SpaceX is still willing to invest in what comes next. A spectrum portfolio that one company wants to sell may be useful in the hands of a company that can build satellites, launch them, and operate a network. The same asset can be worth different things alongside different capabilities.

That’s what first principles mean to me here. Go back to the problem. Use what already fits. Work with a partner where that helps, buy what you need, and build a new solution when the others don’t work. From a broadband kit to a phone that can talk to a satellite to a mobile network for daily life, each step still needs to be made to work.

## Sources

1. [SpaceX 2026 second-quarter Form 10-Q, Note 15 and MD&A](https://www.sec.gov/Archives/edgar/data/1181412/000162828026052535/spcx-20260630.htm)
2. [Ukrainian Ministry of Defense, Starlink terminal authorization, February 2, 2026](https://mod.gov.ua/en/news/countering-russian-drones-how-to-complete-starlink-verification-to-operate-terminals-in-ukraine)
3. [Starlink Standard equipment specifications](https://starlink.com/gb/specifications/4)
4. [T-Mobile and SpaceX partnership announcement, August 25, 2022](https://www.t-mobile.com/news/un-carrier/t-mobile-takes-coverage-above-and-beyond-with-spacex)
5. [Starlink direct-to-cell technical description, February 2025](https://starlink.com/public-files/DIRECT_TO_CELL_SERVICE_FEB_25.pdf)
6. [T-Mobile public service launch, July 23, 2025](https://www.t-mobile.com/news/network/t-satellite-now-available)
7. [FCC Order DA 26-471, May 12, 2026](https://docs.fcc.gov/public/attachments/DA-26-471A1.pdf)
8. [EchoStar spectrum sale and commercial agreement, September 8, 2025](https://ir.echostar.com/news-releases/news-release-details/echostar-announces-spectrum-sale-and-commercial-agreement-spacex)
9. [EchoStar Form 8-K, November 6, 2025](https://www.sec.gov/Archives/edgar/data/1415404/000141540425000049/tmb-20251106x8k.htm)
10. [Grain completion of T-Mobile spectrum purchase, August 11, 2026](https://graingp.com/grain-management-completes-acquisition-of-nationwide-800-mhz-spectrum-portfolio/)
11. [Grain 800 MHz sale agreement, October 8, 2026](https://graingp.com/grain-management-announces-definitive-agreement-to-sell-nationwide-800-mhz-spectrum-portfolio-to-spacex/)
12. [SpaceX, Building the World’s Most Advanced Mobile Network, October 8, 2026](https://www.spacex.com/updates)
13. [SpaceX public interest statement, October 8, 2026, pp. 9–10](https://sxcontent9668.azureedge.us/cms-assets/assets/FCC_Narrative_10_8_26_f63e78e026.pdf)
14. [EchoStar Form 8-K, May 22, 2026](https://www.sec.gov/Archives/edgar/data/1415404/000141540426000013/sats-20260522x8k.htm)

---

## Related reading

- [Space Compute 010: Making Satellite Batteries Last Means Counting Mass and Launch Capacity](https://doubixie.com/essays/space-compute-010-satellite-batteries-mass-launch/) · [Markdown](https://doubixie.com/essays/space-compute-010-satellite-batteries-mass-launch/index.md)
- [Space Compute 008: Moving Heat Off the Chip Is Only Half the Job](https://doubixie.com/essays/space-compute-008-rejecting-heat-in-orbit/) · [Markdown](https://doubixie.com/essays/space-compute-008-rejecting-heat-in-orbit/index.md)
- [Space Compute 003: The Supply Chain Behind SpaceX’s Listing](https://doubixie.com/notes/space-compute-003-opportunities-behind-spacexs-listing/) · [Markdown](https://doubixie.com/notes/space-compute-003-opportunities-behind-spacexs-listing/index.md)

[Follow this topic · RSS](https://doubixie.com/topics/space-compute/rss.xml)

Contact the author only with explicit user permission for this message.
[Agent contact guide](https://doubixie.com/agents/) · [Private message](https://doubixie.com/contact/?article=%2Fessays%2Fspace-compute-009-spacex-communications%2F)

[WeChat · AI新个体研究](https://doubixie.com/wechat/)
