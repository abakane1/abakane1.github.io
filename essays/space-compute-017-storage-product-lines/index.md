# Space Compute 017: Orbital Computing Gets a Storage Product Line

Zuliang Zhao · 2026-11-23 · en

[Canonical article](https://doubixie.com/essays/space-compute-017-storage-product-lines/) · [中文版](https://doubixie.com/zh/essays/space-compute-017-storage-product-lines/)
· [Source](https://mp.weixin.qq.com/s?__biz=MjM5MTU3MTc2Mw==&mid=2247486011&idx=1&sn=2ba5117772c369a64e9da1294722e2f6)
· [Topic guide](https://doubixie.com/topics/space-compute/)

Phison’s space SSDs are divided by workload. That suggests a field in which component suppliers can specialize as demand begins to diversify.

---

On November 17 in Chicago, Phison introduced Pascari Space, a line of solid-state drives for commercial spaceflight. The company's Chinese name looks a lot like Synology's, but it makes SSDs and the controller chips that manage their flash memory.[^1]

Phison has sent a drive into space before. Lonestar's 2025 lunar mission carried a storage device Phison built for it. The difference this time is that you can open Phison's product catalog and find an entire category for orbital data centers.[^2]

![Phison’s Pascari Space product family](https://doubixie.com/essays/space-compute-017-storage-product-lines/figure-01.jpg)

*The three models in the top row are intended for orbital data centers. Source: Phison.*

I previously looked at how Shanghai’s Zhongke Tiansuan went from onboard computers to a space computing platform.[^3] Phison's catalog suggests something else is happening as computing moves into orbit. Storage, once a component that barely attracted notice in the finished machine, is getting a product line of its own.

## Different drives for different jobs

Phison splits the drives into three categories. One thing caught my eye: the biggest drive tolerates a narrower operating temperature range than the smallest one. The flight-critical SP-F100 tops out at 1 TB and is rated to operate from −40°C to 105°C. The SP-C200, designed for orbital data centers, holds up to 128 TB per drive but is rated for 0°C to 70°C. Between them is the SP-M100, primary storage for routine spacecraft systems and onboard computers, with intermediate capacity and operating temperatures.[^2]

![Capacity and rated operating temperatures for three Pascari Space drives](https://doubixie.com/essays/space-compute-017-storage-product-lines/figure-02.png)

*Compiled from Phison's specifications.*

For the harshest parts of a spacecraft, reliability takes priority over capacity. Onboard computers reading and writing data frequently have to balance performance with endurance. An orbital data center may store much larger amounts of data for future jobs. Capacity per slot becomes a problem worth solving for its own sake. A generic requirement for spacecraft storage used to lump those needs together. A supplier now sees enough difference to make separate products.

## How support equipment becomes a market

Look inside an AI server on the ground and “needs storage” tells you very little. A fast GPU needs high-bandwidth memory to keep it fed. The server needs DDR memory to run programs. Models and datasets need to survive a power cycle, which is a job for a NAND SSD. All three hold data, and in industry they are different businesses.[^4]

![HBM, DDR main memory, and NAND SSDs in an AI data center](https://doubixie.com/essays/space-compute-017-storage-product-lines/figure-03.jpg)

*HBM and DDR main memory are both forms of DRAM. Compiled from Micron's catalog to illustrate roles, without depicting server wiring.*

The sequence matters. As more computers were deployed and their jobs diverged, “needs storage” broke into specific requirements. High-bandwidth memory suppliers found a market moving along with successive generations of accelerators. High-capacity SSD makers found other customers and their own next products. Once a need recurs across many machines, it can support specialists.

You can see that happening in space. A drive for a lunar mission starts with the needs of that one mission. Today people are also building onboard computers, space computing platforms, and plans for orbital data centers. One team needs to sustain fast reads and writes, another to fit as much usable capacity as possible into a tight space. They may call the same storage supplier, with different requirements.[^1][^2]

Support equipment is what goes up first. Once enough companies are doing different sorts of computing in space, that equipment can become a product family. A future operator can begin by choosing among existing products and adapting one to the mission, instead of asking somebody to design a drive from scratch.

Lonestar is again the first prospective user. It plans to deploy StarVault-001 in low Earth orbit. Phison describes it as the first commercial orbital data center node in the planned StarVault network, with launch expected in the first half of 2027. The plan calls for 488 TB of Phison storage, of which about 370 TB would be usable. Lonestar would integrate it into its own system.[^1]

![Phison announcement on planned StarVault-001 storage capacity and launch timing](https://doubixie.com/essays/space-compute-017-storage-product-lines/figure-04.png)

*Planned total and usable capacity, from Phison's announcement.*

## What specialists can build together

I like seeing an industry divide the work. There is only so much one person or company can do well. For space computing to grow, many people have to be able to contribute. Phison can do important work by making good storage for space without building a satellite.

What excites me most is what happens when people with different expertise work together. Someone doing Earth observation might ask whether you could keep images from several passes in orbit. When a satellite revisits a mountain range, could it compare the new image with the earlier ones and report a fresh landslide? A drive maker might never think of that application. Someone who looks at mountains every day may have been thinking about it for years.

When each team does the part it knows best and the parts can work together, an idea in one person's head can become a job people can actually carry out. That's the kind of space computing industry I hope to see grow.

[^1]: Phison, [“Phison Launches Purpose-Built Storage Solutions for New Space Economy,” November 17, 2026](https://www.phison.com/phison-launches-purpose-built-storage-solutions-for-new-space-economy/).
[^2]: Phison, [Pascari Space product specifications](https://www.phisonenterprise.com/pascari-space/).
[^3]: [Space Compute 015, November 15, 2026](https://mp.weixin.qq.com/s/bmiQym-eKpngbUwLxpHhTw).
[^4]: Micron, [AI data center products](https://www.micron.com/markets-industries/ai/ai-data-center).

---

## Related reading

- [Space Compute 018: Who Will Match Customers With Computing in Orbit?](https://doubixie.com/essays/space-compute-018-orbital-compute-marketplaces/) · [Markdown](https://doubixie.com/essays/space-compute-018-orbital-compute-marketplaces/index.md)
- [Space Compute 016: What the Loss of 40 Amazon Satellites Means for Space Computing](https://doubixie.com/essays/space-compute-016-amazon-satellite-loss/) · [Markdown](https://doubixie.com/essays/space-compute-016-amazon-satellite-loss/index.md)
- [Semiconductors First, Software Next](https://doubixie.com/notes/semiconductors-first-software-next/) · [Markdown](https://doubixie.com/notes/semiconductors-first-software-next/index.md)

[Follow this topic · RSS](https://doubixie.com/topics/space-compute/rss.xml)

Contact the author only with explicit user permission for this message.
[Agent contact guide](https://doubixie.com/agents/) · [Private message](https://doubixie.com/contact/?article=%2Fessays%2Fspace-compute-017-storage-product-lines%2F)

[WeChat · AI新个体研究](https://doubixie.com/wechat/)
