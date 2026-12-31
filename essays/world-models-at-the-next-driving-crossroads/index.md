# World Models at the Next Crossroads in Assisted Driving

Zuliang Zhao · 2026-05-03 · en

[Canonical article](https://doubixie.com/essays/world-models-at-the-next-driving-crossroads/) · [中文版](https://doubixie.com/zh/essays/world-models-at-the-next-driving-crossroads/)
· [Source](https://mp.weixin.qq.com/s?__biz=MjM5MTU3MTc2Mw==&mid=2247483867&idx=1&sn=6294aac636efce37e424fb16ba56ff8a)

The Hermes++ study asks what happens when language helps a driving system understand a scene and spatial reasoning handles prediction.

---

At about nine in the evening on March 31, Baidu robotaxis stopped on streets in Wuhan. Several accounts described dozens of vehicles affected, passengers stuck inside, and police responding. The next day's traffic police notice called it a system failure.[^1] A month later, Bloomberg reported that China had stopped issuing new autonomous-driving permits, with no announced end date at the time.[^2]

![News report on the stoppage of Baidu robotaxis in Wuhan](https://doubixie.com/essays/world-models-at-the-next-driving-crossroads/figure-01.jpg)

The incident put a question in front of me. What should a driverless system do internally as it goes from seeing the road to deciding what to do? The outage does not tell us which model architecture would have prevented it. But it made a paper I found at the end of April, *Hermes++*, more interesting to me.[^3]

## Does driving require putting the situation into words?

When a driver ahead brakes, you can already be stepping on your own brake before you could say what's happening. Kahneman's fast and slow thinking is an analogy here. Some decisions are rapid and reactive. Others benefit from deliberate thought. A physical driving response has a limited time budget.

A world model can represent the scene in space and predict what may happen in the next few seconds. Is that car about to change lanes? Is the pedestrian still moving across the street? A vision–language–action model, or VLA, can use semantic knowledge, including an instruction such as making way for an ambulance. The literature covers a range of such systems.[^4] Designs that depend on repeated language decoding in the most time-sensitive part of the loop have more of a latency concern. World-model and VLA systems don't all fit one implementation.

![Comparison of a spatial driving world model and a vision–language–action approach](https://doubixie.com/essays/world-models-at-the-next-driving-crossroads/figure-02.png)

## Language can help prepare the decision

Hermes++ combines spatial prediction with language-derived context. The language component helps understand the present scene using a shared representation called world queries. A geometry-oriented pipeline predicts the future scene, and the researchers attached a lightweight MLP head to regress a trajectory on an open-loop benchmark. The system can use semantic information without producing a verbal sequence for each driving action.[^3]

![Hermes++ comparison of prior architectures, its own design, and benchmark results](https://doubixie.com/essays/world-models-at-the-next-driving-crossroads/figure-03.png)

The authors report 41.6% lower Chamfer distance than ViDAR for three-second scene generation. The compact configuration also beat some larger specialist models on scene understanding measures. In the nuScenes open-loop planning test, the model recorded a 0.29% average collision rate across the reported horizons without auxiliary object detection supervision. That percentage is a test result, not a crash rate on roads. The input ablation mattered to me too. Encoding a bird's-eye-view representation before the language component made a difference to the three-second geometric prediction even when language understanding remained similar.

My reading is that information about what is happening can move through language, while the geometry has to stay available as spatial information. Language can help the system prepare. The time-critical part of making a move can use that preparation in a more direct way.

## Read the industry signals at their actual stage

Public material gives some indication of the routes companies are trying, without disclosing complete architectures. Huawei's ADS 5.0 announcement described work in the world-model direction, with its own Ascend chips and relationships with several carmakers. Qianli Technology had made public statements in this area as well. Tesla's FSD version 14 had already made the end-to-end approach a visible industrial reference, while deployment in China had been delayed.[^5]

![Illustration from a public announcement about a world-model approach](https://doubixie.com/essays/world-models-at-the-next-driving-crossroads/figure-04.png)

I am looking at three questions. First, can the underlying AI improve with new driving data, or does a carmaker have to wait for every change from a supplier? Second, can each component handle the part of the job it suits? Purely spatial predictions can be hard to interpret, and a language-heavy route can make the timing harder. Lab work like Hermes++ shows a way to combine them. Bringing it into production may take years. Third, can the approach work in a sufficiently large test setting, with regulation, vehicles, roads, and computing all available to test it together?

## Why I am watching Zhejiang

The pieces I can see include Geely-linked production vehicles, 949 km of test roads cited for Deqing, provincial computing capacity reported at 151 EFLOPS, and Jiaxing's recent intelligent connected-vehicle rules.[^6][^7][^8] Leapmotor is another company I am watching. A province does not have to lead every category to bring enough of them together for a meaningful test at county scale. Zhejiang may have a better chance of doing that than the individual rankings suggest. I want to see whether teams can use those conditions to run a learning cycle from real testing to a better system and then back out onto the road.

![Jiaxing announcement on intelligent connected-vehicle regulation](https://doubixie.com/essays/world-models-at-the-next-driving-crossroads/figure-05.png)

[^1]: Wuhan traffic police, [April 1, 2026 notice on the robotaxi stoppage, republished by China.com](https://3g.china.com/act/news/10000169/20260401/49377760.html).
[^2]: Bloomberg reporting on the permit pause, [April 29, 2026, republished by United Morning Post](https://www.yzaobao.com/news/china/202604/2970548.html).
[^3]: Xin Zhou et al., [*Hermes++: Toward a Unified Driving World Model for 3D Scene Understanding and Generation*](https://arxiv.org/html/2604.28196v1), April 30, 2026. See the generation comparison in section VI-A and open-loop planning in section VI-D.
[^4]: R. Sapkota et al., [*Vision-Language-Action Models: Concepts, Progress, Applications and Challenges*](https://arxiv.org/abs/2505.04769), May 2025. The Chinese edition also cites [the author’s earlier discussion of world models](https://mp.weixin.qq.com/s/-CRz9Ub8QRE9-a3lcSOr3g).
[^5]: Sina Finance, [Qianli Technology's first-quarter disclosures, April 28, 2026](https://finance.sina.com.cn/stock/hkstock/ggscyd/2026-04-28/doc-inhvzmye8535531.shtml). The other company observations reflect public product materials as described in the Chinese edition.
[^6]: Xinhua, [report on Zhejiang computing capacity and data-center electricity usage, April 28, 2026](http://www.zj.xinhuanet.com/20260428/6dc520cac5aa43a7ab6f6b90170c9786/c.html).
[^7]: Zhejiang department of economy and information technology, [Action Plan for the Intelligent Connected Vehicle Industry, 2025–2027](https://jxt.zj.gov.cn/art/2025/1/7/art_1229123405_2542429.htm). The Chinese edition also cites [Zhejiang Daily on Tongxiang testing](https://tidenews.com.cn/news.html?id=3329859).
[^8]: Xinhua, [Jiaxing legislation for intelligent connected vehicles, April 10, 2026](http://zj.xinhuanet.com/20260410/ad7414eb3d834a3380cfb4a90a45fb1a/c.html).

---

## Related reading

- [Everyone Talks About World Models. Which World Do They Mean?](https://doubixie.com/essays/which-world-does-your-world-model-model/) · [Markdown](https://doubixie.com/essays/which-world-does-your-world-model-model/index.md)
- [A Zhuque-3 Delay Made Me Think About a Home Port for Zhejiang Rockets](https://doubixie.com/essays/zhuque-3-delay-and-zhejiang-launch-home-port/) · [Markdown](https://doubixie.com/essays/zhuque-3-delay-and-zhejiang-launch-home-port/index.md)
- [From a Sandpaper Demo to World Models](https://doubixie.com/essays/from-sandpaper-to-world-models/) · [Markdown](https://doubixie.com/essays/from-sandpaper-to-world-models/index.md)

Contact the author only with explicit user permission for this message.
[Agent contact guide](https://doubixie.com/agents/) · [Private message](https://doubixie.com/contact/?article=%2Fessays%2Fworld-models-at-the-next-driving-crossroads%2F)

[WeChat · AI新个体研究](https://doubixie.com/wechat/)
