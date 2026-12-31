# Why Guangdong and Qinghai Both Put Token Factories in Their Computing Plans

Zuliang Zhao · 2026-11-29 · en

[Canonical article](https://doubixie.com/essays/guangdong-qinghai-token-factories/) · [中文版](https://doubixie.com/zh/essays/guangdong-qinghai-token-factories/)
· [Source](https://mp.weixin.qq.com/s?__biz=MjM5MTU3MTc2Mw==&mid=2247486098&idx=1&sn=59994fb0f7f64903a2b4736b79375387)
· [Topic guide](https://doubixie.com/topics/token-economics/)

One province brings manufacturing and cross-border demand, the other abundant renewable power. Both are looking for a way to sell metered model services.

---

Guangdong published its *15th Five-Year Plan for Computing Development* on November 26. The provincial government approved it, and the provincial government services and data bureau issued it jointly with the development and reform commission. The document is dated November 6.[^1]

As early as June, *Economic Information Daily* found that all 31 provincial-level five-year plan outlines mentioned computing capacity.[^2] Guangdong took the extra step of writing a five-year plan just for computing. I checked whether anyone else had done the same, and found that Qinghai had issued its own *15th Five-Year Plan for Green Computing Industry Development* on August 25.[^3] A dedicated plan tells you how seriously each province is taking it.

![Report on computing in all 31 provincial-level five-year plan outlines](https://doubixie.com/essays/guangdong-qinghai-token-factories/figure-01.png)

*Excerpt from Economic Information Daily via Xinhua, June 5, 2026.*

Guangdong wants to connect the Pearl River Delta's manufacturing, internet, and cross-border businesses to computing services. Qinghai wants to use local renewable electricity to bring in more model deployment and operations. But both plans use the same very specific term: **token factory**.

![Guangdong plan notice and excerpt from Box 10 on the token economy](https://doubixie.com/essays/guangdong-qinghai-token-factories/figure-02.png)

*Source: Guangdong government services and data bureau, November 26, 2026.*

![Excerpt from the policy interpretation of Qinghai's green computing plan](https://doubixie.com/essays/guangdong-qinghai-token-factories/figure-03.png)

*Source: Qinghai policy explanation, republished by Keceyun, September 2026.*

| | Guangdong's computing development plan[^1] | Qinghai's green computing industry plan[^3][^4] |
| --- | --- | --- |
| Issuer and date | Government services and data bureau and development and reform commission. Dated November 6 and made public November 26. | Provincial government. Dated August 25. |
| Where token factories appear | Box 10 on the token economy, under modern services in Part V. | Part VII sets out green token factories, trading and distribution, and exploration of token exports. |
| Starting conditions | Manufacturing and cross-border demand is concentrated in the Pearl River Delta. Low-latency sites must also consider clean power supply. | Over 93% of installed generating capacity is clean, according to a March provincial industry event. The priority is making useful products from power locally.[^5] |
| Geography and workloads | Guangzhou and Shenzhen focus on low-latency jobs. By 2030, the target for network latency from Shaoguan to major cities in the province is 5 ms or less. | Shift Xining–Haidong data centers from storage toward computing, while Haixi and Hainan prefectures emphasize disaster recovery, rendering, and training. |
| Measures | Support token trading areas on the Guangzhou and Shenzhen data exchanges, cross-border services through Shantou's undersea cables, and a designated cross-border computing zone in Shaoguan. | Turn green power into green compute and then green tokens. Improve metering, pricing, and settlement, and explore overseas services. |

## What does a token factory deliver?

A company using a model for its work wants dependable results, fast responses, and a reasonable cost per million tokens. Several figures from 2026 show what is taking shape on both sides of this market.

| Measure | Public figure | Scope |
| --- | --- | --- |
| Average daily token calls nationwide, March 2026 | More than 140 trillion, compared with about 100 billion in early 2024 | People's Daily, citing the National Data Administration.[^6] |
| Average daily token calls nationwide, June 2026 | More than 500 trillion as of the end of June in one report. A separate CCTV report gives more than 175 trillion by June. | Both are lower bounds, with too little information on what was counted to reconcile them.[^7][^8] |
| Inference share of Chinese intelligent computing demand in 2030 | Projected to reach 85% | Forecast by CCID Research Institute deputy director Liu Wenqiang at the 2026 World Computing Conference.[^9] |
| Utilization of intelligent compute card-hours in China in 2025 | Roughly 36.8%, or about 1.4 billion card-hours used out of 3.8 billion available | Xinhua citing the China Academy of Information and Communications Technology. This measures card-hours rather than vacancy in data centers.[^10] |

I looked at why this calls for token factories in [the note on Tencent's open-source release](https://doubixie.com/notes/tencent-open-source-token-factory-signal/). **A token factory takes an operating data center and adds model deployment, inference optimization, and usage-based billing.** The racks, power supply, and power usage effectiveness still matter. In delivering to customers, operators are also beginning to compare output tokens per second per watt, or tokens generated per kilowatt-hour, with model, precision, input and output lengths, and latency requirements held constant. The product is shifting from rented compute time to a metered model service.

## Qinghai has power it wants to put to work

Qinghai's plan calls for a three-stage conversion from green electricity to green computing to green tokens.[^4] It proposes moving existing data centers in Xining–Haidong from storage toward computing. Haixi and Hainan prefectures would use their clean power and desert land for jobs such as disaster recovery, rendering, and training.[^3]

![China Mobile's Plateau Big Data Center](https://doubixie.com/essays/guangdong-qinghai-token-factories/figure-04.jpg)

*Source: Xinhua, November 26, 2024.*

A green token center reportedly began operating in the second phase of China Mobile's Plateau Big Data Center in Qinghai, with the local “Qingke Token” compute card product offering access to model APIs.[^11] Two workloads reported this year illustrate different ways to use renewable computing in western China.

Qwen's Lunar New Year “first cup of milk tea” campaign passed 10 million orders in nine hours and reached 800,000 requests per second. Those were figures for the overall campaign. A particular Qinghai computing cluster that helped support it used 100% renewable electricity.[^12]

In a July 14 scheduling test, Wuxi transferred some non-real-time jobs to Qinghai University's supercomputing center, while some local Qinghai jobs were rescheduled for midday. The two adjustments together moved approximately 2 PFLOPS of compute and increased renewable electricity use by about 984 kWh.[^13]

![Solar thermal tower at Delingha, Haixi Prefecture, Qinghai](https://doubixie.com/essays/guangdong-qinghai-token-factories/figure-05.jpg)

*Photograph published by Xinhua's Outlook magazine, February 24, 2026.*

## Guangdong is building markets and cross-border routes

Guangdong is focusing on trading platforms and cross-border links. The Guangdong Token Trading and Service Center opened in Guangzhou's Nansha district on July 30. The province's government services and data bureau coordinates the project, which is based on the Guangzhou Data Exchange.[^14] On November 11, the Wanshu Yuanqi platform went live in Guangzhou's Yuexiu district. Twelve providers signed agreements to join, and Guangdong United Electronic Service signed as a buyer.[^15]

![Opening ceremony for the Guangdong Token Trading and Service Center in Guangzhou's Nansha district](https://doubixie.com/essays/guangdong-qinghai-token-factories/figure-06.jpg)

*Source: Guangzhou government services and data bureau, July 30, 2026.*

Shantou tested a route where a request from overseas enters an isolated zone and the inference result returns over undersea cable.[^16] By September, public reporting described company approvals to operate services in Shantou, the opening of Shaoguan's cross-border computing zone, and service agreements between China Unicom's Shaoguan operation and companies in Hong Kong and Macao.[^17]

![Schematic of Shaoguan's cross-border computing zone](https://doubixie.com/essays/guangdong-qinghai-token-factories/figure-07.jpg)

*Source: Southern Metropolis Daily via the Greater Bay Area portal, September 15, 2026.*

![Shantou exhibition on developing a hub for token exports](https://doubixie.com/essays/guangdong-qinghai-token-factories/figure-08.jpg)

*Source: Southern Metropolis Daily via the Greater Bay Area portal, September 15, 2026.*

## What would a network let people make?

If enough customers place repeat orders, token factories have a reason to form a network. A customer orders in one place, the platform finds a suitable facility, and when the work is done both sides agree on the bill. A company that can bring together recurring industry demand might anchor a supply chain. A platform that schedules, meters, and settles jobs across several regions might become a hub. Guangdong and Qinghai's dedicated plans take a first step from different starting points. It's an unusual opportunity.

What I'm most looking forward to is what individual people can build once the network exists. If metered access becomes easier and more reliable, small teams and individuals could spend more time on the work in front of them. The result that fits into factories and into our hands might be a robot at home, a robotic arm on a production line, or a new use for the phone we carry every day.

I want to see who gets one of those things working first.

*Project progress, policy statistics, and market figures reflect public information available through November 26, 2026.*

[^1]: Guangdong government services and data bureau and development and reform commission, *15th Five-Year Plan for Computing Development*. [Official notice](https://zfsg.gd.gov.cn/zwgk/gggs/content/post_4976840.html) and [reproduction of the full text](https://www.smartcity.team/policies/xinjijian/%E5%B9%BF%E4%B8%9C%E7%AE%97%E5%8A%9B%E5%8D%81%E4%BA%94%E4%BA%94%E8%A7%84%E5%88%92/).
[^2]: Economic Information Daily via Xinhua, [review of 31 provincial five-year plan outlines, June 5, 2026](https://www.xinhuanet.com/tech/20260605/9df13fc3533b49299e6744c01f2ee006/c.html).
[^3]: Qinghai government, *15th Five-Year Plan for Green Computing Industry Development*. [Official publication](https://www.qinghai.gov.cn/xxgk/xxgk/fd/zfwj/202608/t20260831_429553.html) and [full-text reproduction](https://www.escn.com.cn/news/show-2268619.html).
[^4]: Qinghai's [official policy explanation](https://qhh.qinghai.gov.cn/html/1072/2026-09-01/content-4443.html) and [full-text reproduction](https://www.keceyun.com/policy/newsdetail/779355.html).
[^5]: Xinhua, [Qinghai green computing industry event, March 28, 2026](https://www.xinhuanet.com/20260328/9ec4640041dd4f2c869783eba7c8571a/c.html).
[^6]: People's Daily via the National Data Administration, [national daily token calls, March 25, 2026](https://www.nda.gov.cn/sjj/swdt/mtsy/0325/20260325113219152129329_mobile.html).
[^7]: Hunan industry and information technology department, [World Computing Conference report, November 23, 2026](https://gxt.hunan.gov.cn/gxt/ztzl/2026sjjsdh/qyfwnhqzcd/202611/t20261123_34108162.html).
[^8]: CCTV Science, [CCID estimate, November 3, 2026](https://kepu.cctv.cn/2026/11/03/ARTI8hfZ6Vw7KCZx5EkzxMs0261102.shtml).
[^9]: Xinhua, [interview with Liu Wenqiang at the World Computing Conference, November 20, 2026](https://www2.xinhuanet.com/tech/20261120/8bf8f8fdba4c45b2b63720f6a71b9119/c.html).
[^10]: Xinhua, [CAICT figures on intelligent computing card-hours, September 21, 2026](https://www1.xinhuanet.com/info/20260921/2a77e6525a7f41c396bd766c4d50ed6a/c.html).
[^11]: Sina Finance, [China Mobile's Qinghai green token center and Qingke Token product, September 30, 2026](https://finance.sina.com.cn/jjxw/2026-09-30/doc-initqzmf2513943.shtml).
[^12]: Qinghai News, [Qwen's Lunar New Year promotion and Qinghai computing support, March 27, 2026](https://www.qhnews.com/newscenter/system/2026/03/27/030534670.shtml).
[^13]: China Energy News, [Wuxi–Qinghai and midday scheduling test, July 27, 2026](https://paper.people.com.cn/zgnyb/pc/content/202607/27/content_30171890.html).
[^14]: Guangzhou government services and data bureau, [opening of the Guangdong Token Trading and Service Center, July 30, 2026](https://zsj.gz.gov.cn/tpxw/content/post_10945774.html).
[^15]: Yangcheng Evening News, [launch of Wanshu Yuanqi, November 12, 2026](https://ep.ycwb.com/epaper/ycwb/html/2026-11/12/content_2975_772011.htm).
[^16]: Shantou government, [CCTV report on isolated-zone inference and the undersea cable](https://www.shantou.gov.cn/stszcwyh/zwgk/content/post_2532718.html).
[^17]: Southern Metropolis Daily via the Greater Bay Area portal, [Shantou service approvals and the Shaoguan cross-border zone, September 15, 2026](https://www.cnbayarea.org.cn/news/focus/content/post_1338663.html).

### Additional sources listed in the Chinese edition

- [National token operations center survey](https://www.digitalchina.gov.cn/2026/xwzx/szkx/202610/t20261016_5382670.htm), [green token factory technical white paper](https://www.wangsu.com/wos/published/news/20261020115128087/1792468273858_%E7%BB%BF%E8%89%B2%E8%AF%8D%E5%85%83Token%E5%B7%A5%E5%8E%82%E6%8A%80%E6%9C%AF%E7%99%BD%E7%9A%AE%E4%B9%A6.pdf), and [Wuxi computing project agreement](https://www.wnd.gov.cn/doc/2026/05/17/4776681.shtml).
- [Estimate of Beijing's token consumption](https://www.beijing.gov.cn/fuwu/lqfw/gggs/202610/t20261008_4892953.html), [Qujing's computing network](https://www.beijing.gov.cn/fuwu/lqfw/gggs/202611/t20261124_4956077.html), and [interview with its CEO](https://finance.eastmoney.com/a/202611123929358323.html).
- [Haizhu loan case](https://www.haizhu.gov.cn/gzhztz/gkmlpt/content/11/11010/post_11010892.html), [Bank of China token loans](https://m.21jingji.com/article/20260820/1207c8a08c72d9ceb298f0e9ad433464.html), [Haizhu model-optimization policy](https://www.haizhu.gov.cn/gzhztz/gkmlpt/content/10/10975/post_10975303.html), and [Agricultural Bank loan cases](https://www.cnfin.com/gs-lb/detail/20260817/4456367_1.html).
- [Yancheng's token vouchers](https://www.yancheng.gov.cn/art/2026/11/23/art_34238_4470081.html), [Qingdao's short-drama trial](https://www.qingdaonews.com/app/content/2026-09/24/content_23758399.htm), and [Zhejiang's supply and demand lists](https://www.qdes.cn/pc/policy/publicityDetailsPage?id=748d61d9-2e4b-4fb4-92e6-996071a32e3d).

---

## Related reading

- [Buying Tokens Is Easy. Measuring Results Is the Hard Part.](https://doubixie.com/essays/buying-tokens-is-easy-measuring-results-is-hard/) · [Markdown](https://doubixie.com/essays/buying-tokens-is-easy-measuring-results-is-hard/index.md)
- [Why Open-Source AI Needs a Benchmark Token Price to Win](https://doubixie.com/essays/why-open-source-ai-needs-a-benchmark-token-price/) · [Markdown](https://doubixie.com/essays/why-open-source-ai-needs-a-benchmark-token-price/index.md)
- [Why Tencent's Cross-Model Inference Release Matters for Token Factories](https://doubixie.com/notes/tencent-open-source-token-factory-signal/) · [Markdown](https://doubixie.com/notes/tencent-open-source-token-factory-signal/index.md)

[Follow this topic · RSS](https://doubixie.com/topics/token-economics/rss.xml)

Contact the author only with explicit user permission for this message.
[Agent contact guide](https://doubixie.com/agents/) · [Private message](https://doubixie.com/contact/?article=%2Fessays%2Fguangdong-qinghai-token-factories%2F)

[WeChat · AI新个体研究](https://doubixie.com/wechat/)
