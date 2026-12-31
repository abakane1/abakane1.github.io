# Space Compute 018: Who Will Match Customers With Computing in Orbit?

Zuliang Zhao · 2026-11-26 · en

[Canonical article](https://doubixie.com/essays/space-compute-018-orbital-compute-marketplaces/) · [中文版](https://doubixie.com/zh/essays/space-compute-018-orbital-compute-marketplaces/)
· [Source](https://mp.weixin.qq.com/s?__biz=MjM5MTU3MTc2Mw==&mid=2247486055&idx=1&sn=4fa4bfcbdf120df676419d0912d939b3)
· [Topic guide](https://doubixie.com/topics/space-compute/)

Kunlunyuan is trying to organize work across satellites. The business depends on access to capacity, reliable delivery, and customers willing to return.

---

I had assumed two kinds of companies would take on space computing. Hardware makers would build up from chips and boards to power and cooling. Satellite operators with remote-sensing data would bring some processing along as they built their constellations. Then I looked at Kunlunyuan and saw a third possibility.

On November 19, Rednet reported from the 2026 World Computing Conference, where Kunlunyuan was showing AgentComputer terminals for local computing. There was a 27-inch all-in-one, a laptop, and a four-liter desktop. In the interview, chair Zeng Ting said people could stay on the ground while their tasks went into orbit.[^1]

![Kunlunyuan's local computing terminals at the 2026 World Computing Conference](https://doubixie.com/essays/space-compute-018-orbital-compute-marketplaces/figure-01.jpg)

*Source: Rednet, November 19, 2026.*

The next day in Changsha the company announced its Yuanjing Constellation plan, with proposals to host jobs and schedule them across heterogeneous computing equipment.[^2] Kunlunyuan started in terrestrial AI products and software. I see what it is trying to do in space as a kind of brokerage: put satellite resources together and take jobs from customers. It reminds me of Taobao's role connecting many sellers with many buyers. That a space computing company is trying it is worth noticing. It has to find both computing capacity it can call on and real jobs to run.

## Why do some jobs belong in orbit?

Set aside large orbital data centers for a moment. For jobs whose data originates in orbit, the immediate question is how soon it can get to Earth, how much has to be sent, and whether the answer will come back in time. Lab engineer Li Chao of Zhejiang Lab gives an example from imaging: a model can detect clouds that make an observation useless and adjust what the satellite does next.[^3] Downlinks take bandwidth and the right communications window. Screening and identifying useful results aboard the spacecraft can reduce what needs to be sent and shorten response times. To rely less on immediate commands from Earth, spacecraft also need autonomous planning and recovery from faults. The compute payload and the application software have to work together.

On July 24, 2026, a Lijian-1 Yao-15 carried five satellites into orbit. They included Jitianxing A-04, also called the Yunjian-MetaX satellite, co-developed with Xuntian Qianhe. Xiguang-2 03, associated with Xinghuo Chuanming, flew on the same launch.[^4][^5]

Zhejiang Lab developed the Yunjian-MetaX satellite with MetaX, Yunjian Information, Xuntian Qianhe, Zhejiang University City College, and other partners. It carried a compute payload based on a MetaX GPU, a satellite router, and a laser communications terminal. MetaX listed in-orbit reliability testing of the Chinese GPU as a mission objective.[^6] Tide News also reported that it carried Zhejiang Lab's embodied-intelligence satellite model.[^5]

![Yunjian-MetaX satellite being developed on the ground](https://doubixie.com/essays/space-compute-018-orbital-compute-marketplaces/figure-02.jpg)

*Source: MetaX, July 25, 2026.*

Zhejiang Lab describes itself as a coordinator that neither builds nor owns satellites.[^3] Here is an engineering example of chip makers, server suppliers, research institutions, and spacecraft teams pooling what each can do well. As more suppliers come within reach, coordinating a job across them has more potential value.

![Three-Body Computing Constellation schematic identifying the two computing satellites](https://doubixie.com/essays/space-compute-018-orbital-compute-marketplaces/figure-03.jpg)

*Illustration supplied by Zhejiang Lab. It identifies Xinghuo Chuanming's weather satellite SCS-04-15 and Yunjian-MetaX SCS-04-16. Source: Zhejiang Online, July 29, 2026.*

## How Kunlunyuan proposes to connect the pieces

Kunlunyuan started in Hunan in 2024 and announced its name change and move to Shanghai at the end of June 2026.[^7] It has granted patents in model training, multimodal encoding, and partitioning computing equipment.[^8] Its November 21 D-PIN white paper proposes bringing distributed capacity together so that it can be measured, scheduled, verified, and billed.[^9]

It already works through partners on the ground. In July, Sixunited said it would take responsibility for device structure, heat dissipation, and mass production, with Kunlunyuan providing models, inference acceleration, and agent technology.[^10] Securities Times' e-company reported a similar arrangement in regional infrastructure. Jishi Media signed an agreement with Kunlunyuan during the conference to build an intelligent computing node in northeast China. The proposed first phase calls for 100 P of media-specific computing capacity.[^11]

The Yuanjing proposal moves that idea into orbit. It calls for hosting jobs in space, scheduling work across heterogeneous orbital computing equipment, and providing real-time token services. The company says onboard platforms would host the models while D-PIN coordinates resources across the nodes.[^2]

![Yuanjing demonstration of a five-satellite network and D-PIN compute scheduling](https://doubixie.com/essays/space-compute-018-orbital-compute-marketplaces/figure-04.jpg)

*Company demonstration screen, not a live monitor of orbital operations. Source: Rednet, November 19, 2026.*

One detail at the event was a first set of “boarding passes.” According to the organizer, the stubs are meant to fly with the L-05 mission. Ticket holders would participate through authorized agents: the customer specifies a goal, and an agent arranges the orbital task.[^12] The event announced framework agreements with 12 partners. The public reports name Xinghuo Chuanming, Dongsheng Aerospace, and Xuntian Qianhe.[^2][^13]

Kunlunyuan says that by October it had launched three early nodes and run inference for a 120-billion-parameter model in orbit on a single node. It plans 11 launches from December 2026 through the end of 2028, for a total of 80 satellites.[^2]

Overseas, there is also an attempt to run a cloud service on a partner's satellite. In October 2025 Crusoe said it would work with Starcloud, aiming to put its cloud platform on a dedicated module toward the end of 2026 and make limited orbital GPU capacity available in early 2027. Under that plan, Crusoe would be the cloud interface through which customers use computing on the satellite.[^14]

![Crusoe and Starcloud's rendering of their partnership](https://doubixie.com/essays/space-compute-018-orbital-compute-marketplaces/figure-05.jpg)

*The plan calls for a cloud service on a dedicated satellite module. Source: Crusoe, October 22, 2025.*

## What the platform would have to prove

I am watching three things: whether there are enough suppliers, whether work can be delivered reliably, and whether customers will keep paying for it.

Start with delivery. Terrestrial experience packaging models, partitioning resources, and scheduling jobs is useful. In orbit the software still has to handle the spacecraft's chips, heat constraints, radiation faults, and interrupted communication links. The Chinese Academy of Sciences team took 12 interrupted upload sessions to install a compressed large model on Dongfang Huiyan Gaofen-01.[^15] A partner that has put a working satellite into orbit is a good starting point. The platform needs to show it can take an order, schedule it, and deliver it, including who responds to a dropped link, a fault, or a failed job.

Would satellite partners give an outside platform access to their capacity? In an October 8 interview, Xinghuo Chuanming described plans for its own private space cloud, allocating computing and task permissions by time and geography.[^16] What can Kunlunyuan give a company building its own customer service? Can it bring in customers the operator wouldn't reach, or reduce the cost of adapting models to several different spacecraft? Standard software and integration for a single operator can be a viable aerospace software business. A marketplace across constellations needs to support common access, service commitments, and settlement across independent suppliers.

Then there is the buyer's cost calculation. Processing data in orbit where it is generated can make sense, as when a satellite identifies ground infrared anomalies before it sends useful results down. That can save bandwidth and time. Sending ordinary terrestrial inference requests into space to generate tokens calls for a separate calculation. How do end-to-end latency and lifetime costs change? A buyer still has to compare accuracy, cost, and delivery time.

I am glad someone is trying to take on this role alongside hardware and data suppliers. New arrangements seldom work smoothly at first. A little time, money, and room for people in different parts of the industry to try things together can produce something none of them expected. I remember a line from venture investing: if it fails, you may lose some money. If you miss it, you may miss an era. Space computing is early enough that the arrival of somebody willing to try a new role is worth a closer look.

[^1]: Rednet, [Kunlunyuan's exhibit at the World Computing Conference, November 19, 2026](https://hn.rednet.cn/content/646055/53/16488122.html).
[^2]: Taibo, attributed to Kunlunyuan, [Yuanjing Constellation announcement, November 23, 2026](https://www.taibo.cn/p/99917). The event was November 20.
[^3]: Zhejiang Online, [onboard AI in low Earth orbit, July 29, 2026](https://zjnews.zjol.com.cn/yc/qmt/202607/t20260729_31816532.shtml).
[^4]: Yicai, [Lijian-1 Yao-15 five-satellite launch, republished by CNR, July 24, 2026](https://tech.cnr.cn/gstj/20260724/t20260724_527726835.shtml).
[^5]: Tide News, [two additions to the Three-Body Computing Constellation, July 24, 2026](https://tidenews.com.cn/news.html?id=3510329).
[^6]: MetaX, [Yunjian-MetaX reaches orbit, July 25, 2026](https://www.metax-tech.com/ndetail/12630.html).
[^7]: Shanghai Securities News, [Kunlunyuan name change and move to Shanghai, July 1, 2026](https://www.cnstock.com/commonDetail/737006).
[^8]: Patent documents [CN121118038B](https://patents.google.com/patent/CN121118038B/zh), [CN119940416B](https://patents.google.com/patent/CN119940416B/zh), and [CN120088346B](https://patents.google.com/patent/CN120088346B/zh).
[^9]: China Daily, [D-PIN white paper, republished by Tonghuashun, November 23, 2026](https://news.10jqka.com.cn/20261123/c682100846.shtml).
[^10]: Sixunited, [WAIC partnership announcement, July 21, 2026](https://www.sixunited.com/New_detail/413.html).
[^11]: Securities Times e-company, [Jishi Media and Kunlunyuan agreement, republished by Sina, November 23, 2026](https://cj.sina.com.cn/articles/view/5597884738/14da8f14202002bcg8).
[^12]: Greater Bay Area Economic Network, [Yuanjing Constellation launch event, republished by Stockstar, November 22, 2026](https://wap.stockstar.com/detail/IG2026112200007962).
[^13]: Taibo, [morning bulletin, November 22, 2026](https://www.taibo.cn/p/99914).
[^14]: Crusoe, [strategic partnership with Starcloud, October 22, 2025](https://www.crusoe.ai/resources/newsroom/crusoe-to-become-first-cloud-operator-in-space-through-partnership-with-starcloud).
[^15]: Institute of Computing Technology, Chinese Academy of Sciences, [onboard computer for a space-based large model](https://www.ict.ac.cn/xwgg/jssxw/202604/t20260422_8189878.html).
[^16]: 36Kr, [interview with Xinghuo Chuanming on infrared satellites and a private space cloud, October 8, 2026](https://www.36kr.com/p/4016831197613956).

The Chinese edition also lists [Hainan Drinda New Energy Technology's 2026 interim report, pages 114 and 116–117](https://www1.hkexnews.hk/listedco/listconews/sehk/2026/0821/2026082101073_c.pdf) among its sources.

---

## Related reading

- [Space Compute 019: Do Satellites Need Environmental Impact Assessments?](https://doubixie.com/essays/space-compute-019-satellite-environmental-impact/) · [Markdown](https://doubixie.com/essays/space-compute-019-satellite-environmental-impact/index.md)
- [Space Compute 017: Orbital Computing Gets a Storage Product Line](https://doubixie.com/essays/space-compute-017-storage-product-lines/) · [Markdown](https://doubixie.com/essays/space-compute-017-storage-product-lines/index.md)
- [Space Compute 003: The Supply Chain Behind SpaceX’s Listing](https://doubixie.com/notes/space-compute-003-opportunities-behind-spacexs-listing/) · [Markdown](https://doubixie.com/notes/space-compute-003-opportunities-behind-spacexs-listing/index.md)

[Follow this topic · RSS](https://doubixie.com/topics/space-compute/rss.xml)

Contact the author only with explicit user permission for this message.
[Agent contact guide](https://doubixie.com/agents/) · [Private message](https://doubixie.com/contact/?article=%2Fessays%2Fspace-compute-018-orbital-compute-marketplaces%2F)

[WeChat · AI新个体研究](https://doubixie.com/wechat/)
