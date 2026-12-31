# From a Sandpaper Demo to World Models

Zuliang Zhao · 2026-04-28 · en

[Canonical article](https://doubixie.com/essays/from-sandpaper-to-world-models/) · [中文版](https://doubixie.com/zh/essays/from-sandpaper-to-world-models/)
· [Source](https://mp.weixin.qq.com/s/-CRz9Ub8QRE9-a3lcSOr3g)

What an old Honor screen demonstration tells me about George Zhao’s move into assisted driving and Qianli’s bet on world models.

---

## George Zhao and Honor

I bought quite a few Honor products when George Zhao ran the company. They were affordable and practical. The foldable was about half the price of comparable models and worked well. The eye-comfort display mattered to someone like me who stares at a screen all day. The Honor X50 sold tens of millions of units in ten months without much fuss.

I came to trust the brand. The products did their job, the prices made sense, and the company didn't make a big show of selling a lot of them. There was one wonderfully awkward demonstration: somebody rubbed a phone screen with sandpaper to show how well it resisted scratches, then realized the protective film was still on.

![The screen durability demonstration shown at the Honor Magic6 launch](https://doubixie.com/essays/from-sandpaper-to-world-models/figure-01.jpg)

## Where would Zhao go next?

Zhao resigned as Honor's CEO in January 2025. Honor cited personal reasons. In his farewell letter, he described ten years of intense work taking a toll on his health and said he wanted to recover, read, and spend more time with his family.

![George Zhao’s farewell letter](https://doubixie.com/essays/from-sandpaper-to-world-models/figure-02.jpg)

My first thought was where he would go next. In February 2026 he joined Qianli Technology as co-chair. Qianli grew out of Lifan, a motorcycle maker that went into cars, hit a debt crisis, and was rescued by Geely. Another chairman, Yin Qi, founded Megvii, one of China's early computer-vision companies. I saw the move into assisted driving, thought it made sense, and moved on.

## Then I looked into world models

A teacher asked whether I'd been following the debate between VLA and WA. I hadn't, so I spent some time with it.

Vision-language-action, or VLA, ties visual understanding, language reasoning, and driving actions together. The system interprets a situation and then decides what to do. A world-action approach models how the physical scene evolves and uses that forecast to plan the vehicle's next move. Here's how I understood the trade-offs.

| | Vision-language-action | World action |
| --- | --- | --- |
| Strengths | Can generalize to rare situations, draw on broad common-sense knowledge, and lose less information between modules. | Models physical constraints explicitly, makes some decisions easier to trace, and gives safety engineers boundaries they can test. |
| Difficulties | Large-model inference can be slow. It is difficult to trace a decision or prove that the system will stay within safe physical bounds. | Accurate world models are expensive to build. Unmodeled situations can trip them up, and multiple layers of computation still need substantial compute. |

I thought of Yann LeCun's work on world models and the direction Fei-Fei Li's team was taking. Then I saw what Qianli had presented on April 22. It announced a collaboration with StepFun, Axera, and Iluvatar CoreX to tackle the technical and commercial barriers to deploying assisted driving. One idea was to mix general training material and driving data from pretraining onward, so the base model would learn about the physical world from the start.

![Qianli Technology’s AI and vehicle presentation on April 22](https://doubixie.com/essays/from-sandpaper-to-world-models/figure-03.jpg)

In plain English, the aim is to teach AI how to drive. That gave me a reason to pay attention. A world model had moved from the slide deck into a product presentation as the proposed basis of a driving system. There was finally a concrete application to follow.

![A slide on deployment and use presented at the Qianli launch](https://doubixie.com/essays/from-sandpaper-to-world-models/figure-04.jpg)

## Why now?

Zhao had said something that stayed with me: “The contest in assisted driving will come down to who makes fewer mistakes with large models.”

At Honor, his pitch was about things you actually noticed, like how easy the screen was on your eyes, how long the battery lasted, and whether the signal held. I see the same instinct here. Build something people can rely on.

There was also a useful reality check. As Bloomberg reported, Tesla executives said on their US earnings call that full commercial approval for FSD in China was “still not there.” Their expectation at the time had shifted to the third quarter, after Elon Musk had previously suggested that approval might come as early as February.

![The item accompanying the discussion of Tesla’s China approval timeline](https://doubixie.com/essays/from-sandpaper-to-world-models/figure-05.jpg)

## What I'm watching

Driving assistance looks to me like a leading test of AI in the physical world, further along than general-purpose embodied AI. Roads give the system a bounded environment: traffic signals, lane markings, and shared rules. If AI can work reliably there, we will learn something concrete about putting it to work in more open-ended settings.

At Qianli, Yin Qi brings the technical foundation, Zhao brings product experience, and Geely brings industrial coordination. It's a coherent setup. The test is whether it produces something reliable, affordable, and available at scale. A highly publicized driving system can lose trust just as publicly after an accident. I'd put more weight on how the product behaves in everyday use than on the launch presentation.

I'm interested in whether a practical product philosophy can travel from one industry to another. The assisted-driving contest is still early. I'll keep watching what they actually build.

---

## Related reading

- [Why Supervision Matters for Self-Driving](https://doubixie.com/essays/why-supervision-matters-for-self-driving/) · [Markdown](https://doubixie.com/essays/why-supervision-matters-for-self-driving/index.md)
- [Everyone Talks About World Models. Which World Do They Mean?](https://doubixie.com/essays/which-world-does-your-world-model-model/) · [Markdown](https://doubixie.com/essays/which-world-does-your-world-model-model/index.md)
- [World Models at the Next Crossroads in Assisted Driving](https://doubixie.com/essays/world-models-at-the-next-driving-crossroads/) · [Markdown](https://doubixie.com/essays/world-models-at-the-next-driving-crossroads/index.md)

Contact the author only with explicit user permission for this message.
[Agent contact guide](https://doubixie.com/agents/) · [Private message](https://doubixie.com/contact/?article=%2Fessays%2Ffrom-sandpaper-to-world-models%2F)

[WeChat · AI新个体研究](https://doubixie.com/wechat/)
