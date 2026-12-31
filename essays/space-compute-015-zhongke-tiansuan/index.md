# Space Compute 015: Zhongke Tiansuan’s Route From Onboard Computers to a Platform

Zuliang Zhao · 2026-11-17 · en

[Canonical article](https://doubixie.com/essays/space-compute-015-zhongke-tiansuan/) · [中文版](https://doubixie.com/zh/essays/space-compute-015-zhongke-tiansuan/)
· [Source](https://mp.weixin.qq.com/s?__biz=MjM5MTU3MTc2Mw==&mid=2247485995&idx=1&sn=9964aac20898093b32fc27825437a6ca)
· [Topic guide](https://doubixie.com/topics/space-compute/)

The Aurora 5000C prototype grew out of work on onboard computing, software, and testing, then found partners and funding in Shanghai.

---

On November 14, Jiefang Daily reported that Zhongke Tiansuan had built an Aurora 5000C space supercomputer prototype in Shanghai and was preparing to test it in orbit.[^1] The accompanying image caught my eye. The computers occupy a small section in the middle. Blue panels extend in both directions and fill most of the frame.[^2]

![Concept rendering of the Tiansuan space computing facility](https://doubixie.com/essays/space-compute-015-zhongke-tiansuan/figure-01.jpg)

*Future configuration for the Tiansuan program. Source: Shangguan News, November 14, 2026.*

Those panels are mostly solar arrays, generating power for the equipment at the center. Add cooling, communications, and operations, and you start to see the scale of the system. **The computer can be compact. Keeping it running in space takes an entire facility.**

That image sent me looking into Zhongke Tiansuan. Its route into space computing began with the onboard computer and is gradually becoming a platform.

## From one computer to coordinated computing

The technology came out of the Chinese Academy of Sciences' Institute of Computing Technology. Han Yinhe, Liu Yaoqi, and other researchers worked on onboard intelligent computing, which eventually became the Aurora line.[^3]

They faced a practical problem. Satellites were collecting more data, but sending it to Earth took bandwidth and meant waiting for a communications window. If a spacecraft could identify and process some of the data itself, it could send useful results instead of every raw observation.

The team dates the work to 2019. In 2022, the Aurora 1000 flew with a Chinese-made AI chip. In 2023, the Aurora 1000-3 demonstrated three computers working together in orbit. In 2024, an Aurora 1000 Huiyan flew aboard Dongfang Huiyan Gaofen-01 and later hosted a large model for use in space.[^4]

![Aurora 1000 Huiyan, as shown at the 2023 Light of Internet Expo](https://doubixie.com/essays/space-compute-015-zhongke-tiansuan/figure-02.jpg)

*Xinhua photo published April 1, 2024.*[^5]

One detail in that deployment stood out. The institute worked with the Beijing Academy of Artificial Intelligence and Wuhan University to compress a model to fit the onboard unit, then installed it in 12 interrupted upload sessions. The demonstrations put image analysis, semantic interaction, and command generation into real orbital tasks. There is a lot of engineering between building a computer and running a model on it. Will the model fit? What happens if the upload is interrupted? How does the hardware recover after a radiation event? Aurora's subsequent work built on experience with those problems.[^3]

## Build a platform more satellites can use

Zhongke Tiansuan was founded in June 2024 to commercialize the technology. Its line came to include onboard computers, modular cards, Aurora OS, and libraries of computing operators.[^4]

The software matters because a computer in orbit has to install applications, run jobs, and allocate resources. Satellites may carry different chips, and their missions use different algorithms. A layer of software can connect the two. One spacecraft might identify objects in imagery while another processes weather data, with some of the hardware and software in common.

![Zhongke Tiansuan's product stack](https://doubixie.com/essays/space-compute-015-zhongke-tiansuan/figure-03.png)

*Compiled from 36Kr's November 2025 interview with the company.*

The hardware is moving in the same direction. Shangguan News reported that the team used the Aurora 3000B to test a scalable module design in 2024. A design that began with a small integrated computer was becoming a system to which you could add modules.[^2]

## Find partners who can put it to work

Zhongke Tiansuan established itself in Shanghai in June 2025. Why commercialize work that originated in Beijing there? From the public record, I see two things Shanghai offered.

First, the company knows computing, but needs manufacturers to integrate its hardware and operators to give it real work in a constellation. Discussing Songjiang in August 2026, Liu pointed to Shanghai Spacecom Satellite Technology and the Qianfan constellation it operates there. Manufacturers including Gesi Aerospace are nearby too. Integration partners and prospective users can work through how the unit goes on the spacecraft, how the interfaces will connect, and what the mission needs.[^6]

![Constellation operations and satellite manufacturing in Songjiang](https://doubixie.com/essays/space-compute-015-zhongke-tiansuan/figure-04.png)

*Compiled from Jiefang Daily's August 31, 2026 report.*

Second, some investors there are willing to fund long engineering cycles. Zhongke Tiansuan raised an angel round of tens of millions of yuan in November 2025, with the Shanghai Future Industry Fund among the lead investors. Liu later said that some investors thought the work was too early and too far from commercial use. The fund was willing to invest while the company was small. Prototyping, environmental tests, and in-orbit testing take time. Early capital helps engineers get through another round before substantial revenue arrives.[^4][^7]

![Angel funding disclosed in November 2025](https://doubixie.com/essays/space-compute-015-zhongke-tiansuan/figure-05.png)

*Compiled from the 36Kr financing report.*

The links are becoming more concrete. By November, Zhongke Tiansuan and Shanghai Spacecom were jointly studying options for improving onboard computing on the second generation of Qianfan satellites. More than ten companies, covering spacecraft development, thermal control, space power, and weather remote sensing, had arrived at the space computing industry base in Songjiang.[^1]

![Space computing industry base in Shanghai's Songjiang district](https://doubixie.com/essays/space-compute-015-zhongke-tiansuan/figure-06.jpg)

*Source: Shangguan News.*[^2]

Weather offers another route to a real application. In August 2026, Yunyao Aerospace and Zhongke Tiansuan signed a strategic cooperation agreement covering onboard weather-data processing, in-orbit model inference, and coordinated computing between orbit and the ground. They also proposed a joint weather AI laboratory. Weather satellites generate data continually, and a forecast provider can put a value on faster processing.[^8]

In October, the China Computer Federation and Zhongke Tiansuan launched the Aurora Fund, inviting universities and institutes to study computing architecture, chips, system software, and applications. Qualifying work may be offered an in-orbit test opportunity.[^9] Shanghai has taken in a set of computing technologies and is helping organize the larger applications and engineering work around it.

![Launch of the CCF–Zhongke Tiansuan Aurora Fund](https://doubixie.com/essays/space-compute-015-zhongke-tiansuan/figure-07.png)

*Source: China Computer Federation, October 2026.*

## What the Aurora 5000C brings together

![Aurora products, with boards in front and cabinets and piping behind](https://doubixie.com/essays/space-compute-015-zhongke-tiansuan/figure-08.jpg)

*Source: Shangguan News.*[^2]

The Aurora 5000C is a rack-scale supercomputer prototype combining dozens of compute cards and different Chinese-made CPUs, GPUs, NPUs, and FPGAs. Launch and in-orbit testing are the next steps.[^1] The visible piping brings into focus a problem I looked at [earlier in the series](https://mp.weixin.qq.com/s?__biz=MjM5MTU3MTc2Mw==&mid=2247485704&idx=1&sn=29dd1e961ce121b6549e7db5b7aa6270&scene=21#wechat_redirect). Heat first has to leave the chips, then travel to a surface that radiates it into space. Keeping many cards running puts power, heat rejection, and fault tolerance into the same engineering problem.[^10]

The 5000C follows naturally from the earlier work on adapting chips, coordinating computers, running software, and dealing with heat. Under the Tiansuan plan, Aurora 5000 series systems would serve as computing nodes alongside power, communications, and operations modules. Its published target is on the order of ten thousand cards in orbit around 2035.[^1] The capabilities already in place give Zhongke Tiansuan a route toward larger platforms. I think it is one of the players with the most room to grow, and I plan to keep watching it.

[^1]: Jiefang Daily, [Shanghai develops an operational-class space supercomputer payload, November 14, 2026](https://www.jfdaily.com/journal/getMobileArticle.htm?id=545503).
[^2]: Shangguan News, [Aurora 5000C, its product lineage, and original illustrations, November 14, 2026](https://m.sohu.com/a/1101349207_121332532).
[^3]: Institute of Computing Technology, Chinese Academy of Sciences, [large-model computer for use aboard a satellite](https://www.ict.ac.cn/xwgg/jssxw/202604/t20260422_8189878.html).
[^4]: 36Kr, [Zhongke Tiansuan's angel round and product lineup, November 25, 2025](https://eu.36kr.com/zh/p/3567928505433217).
[^5]: Xinhua, [Aurora 1000 Huiyan exhibit photograph, April 1, 2024](https://www.xinhuanet.com/fortune/20240401/36f94c0acd1941d893f6d4d9784ac9c4/c.html).
[^6]: Jiefang Daily, [why Songjiang, republished by the Shanghai government, August 31, 2026](https://www.shanghai.gov.cn/nw4411/20260831/4c1416bd2c934daa85df8d2f84e634da.html).
[^7]: Jiefang Daily, [Shanghai's complementary industries and early-stage investment, republished by Yangpu Times, March 3, 2026](https://yptimes.shyp.gov.cn/html/2026-03/03/content_9404_19333043.htm).
[^8]: Tianjin Port Free Trade Zone, [Yunyao Aerospace–Zhongke Tiansuan strategic agreement, August 4, 2026](https://www.tjftz.gov.cn/contents/6097/382026.html).
[^9]: China Computer Federation, [CCF–Zhongke Tiansuan Aurora Fund call for proposals](https://www.ccf.org.cn/Collaboration/Enterprise_Fund/News/zkts/2026-10-22/942240.shtml).
[^10]: NASA, [“Thermal Control,” State-of-the-Art of Small Spacecraft Technology](https://www.nasa.gov/smallsat-institute/sst-soa/thermal-control/).

---

## Related reading

- [Space Compute 016: What the Loss of 40 Amazon Satellites Means for Space Computing](https://doubixie.com/essays/space-compute-016-amazon-satellite-loss/) · [Markdown](https://doubixie.com/essays/space-compute-016-amazon-satellite-loss/index.md)
- [Space Compute 014: How Should We Measure Compute in Orbit?](https://doubixie.com/essays/space-compute-014-measuring-compute/) · [Markdown](https://doubixie.com/essays/space-compute-014-measuring-compute/index.md)
- [Space Compute 003: The Supply Chain Behind SpaceX’s Listing](https://doubixie.com/notes/space-compute-003-opportunities-behind-spacexs-listing/) · [Markdown](https://doubixie.com/notes/space-compute-003-opportunities-behind-spacexs-listing/index.md)

[Follow this topic · RSS](https://doubixie.com/topics/space-compute/rss.xml)

Contact the author only with explicit user permission for this message.
[Agent contact guide](https://doubixie.com/agents/) · [Private message](https://doubixie.com/contact/?article=%2Fessays%2Fspace-compute-015-zhongke-tiansuan%2F)

[WeChat · AI新个体研究](https://doubixie.com/wechat/)
