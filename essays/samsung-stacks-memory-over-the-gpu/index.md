# Samsung Stacks Memory Over the GPU

Zuliang Zhao · 2026-09-05 · en

[Canonical article](https://doubixie.com/essays/samsung-stacks-memory-over-the-gpu/) · [中文版](https://doubixie.com/zh/essays/samsung-stacks-memory-over-the-gpu/)
· [Source](https://mp.weixin.qq.com/s?__biz=MjM5MTU3MTc2Mw==&mid=2247485445&idx=1&sn=ad63aa0037806202b6f12b56aa40e66a)

Samsung’s zHBM concept illustrates how stacking reshapes the boundary between memory and computing hardware.

---

*This is a personal research note and does not constitute investment advice.*

I've written about demand for memory from inference and agents that operate computers. The next question is whether manufacturers can supply more. Looking at CXMT brought me to another question. If memory and computing increasingly have to be developed together, does the memory supplier take on a different role?

Samsung offered a picture of that change at August's Future of Memory and Storage conference. Its zHBM concept puts memory above the compute chip instead of next to it.[^1] Even before getting to the performance numbers, that placement matters. Bringing the chips together means decisions about wiring, cooling, and manufacturing have to be made together too. What happens to the work and negotiating power each company has?

![Samsung’s FMS presentation showing core dies, an interlayer, the xPU, and substrate](https://doubixie.com/essays/samsung-stacks-memory-over-the-gpu/figure-01.jpg)

*Source: Samsung Semiconductor.*

![Simplified comparison of side-by-side HBM and vertical zHBM](https://doubixie.com/essays/samsung-stacks-memory-over-the-gpu/figure-02.png)

*Based on Samsung's materials. The illustration does not specify actual sizes or layer counts.*

## Why move the memory above the GPU?

A processor needs to get data in time. Memory may have enough room and still leave the processor waiting if transfers are slow. HBM stacks several layers of memory and places them alongside the GPU, connected by many closely spaced connections.

Samsung proposes going one step further by putting that memory above the compute chip. A shorter path could make data transfers more efficient and reduce the energy they take. HBM already stacks memory internally. What makes zHBM different is the proposed vertical integration between the memory and compute chips. Increasing production helps with the amount a supplier can ship. Changing the structure is a separate way to make memory more useful to computing.[^2]

![Samsung’s projected improvements for the zHBM concept relative to HBM5](https://doubixie.com/essays/samsung-stacks-memory-over-the-gpu/figure-03.png)

*Samsung projects 4–8 times the “performance,” three times the energy efficiency, and more than 50% lower thermal resistance under the indicated comparison conditions. These are concept figures, not production benchmarks or predictions of the speed of a complete application.*

## Stacking puts more decisions in the same room

A GPU produces heat under load. The memory above it has an operating temperature of its own. If keeping memory reliable requires changing the compute chip's layout, the GPU team needs to be involved. A new connection architecture can change how heat moves and bring process and packaging engineers into the same discussion. Samsung's own explanation puts shorter links and improved heat rejection in the same design. Both depend on new stacking and connection techniques.[^2]

![Samsung’s physical concept model with memory above the xPU](https://doubixie.com/essays/samsung-stacks-memory-over-the-gpu/figure-04.jpg)

*FMS 2026 concept display. Source: Samsung.*

Working together already matters for HBM. SK hynix and TSMC announced in 2024 that they would develop future HBM and advanced packaging with input from designers, foundries, and memory suppliers.[^3] zHBM takes that involvement further. The two kinds of chip still have separate work to do. It becomes harder to optimize their contribution to performance independently when one team's design directly changes what the other team can do.

## What work can a memory supplier take on?

For a relatively standard product, the choice comes down to meeting specifications, price, quality, and supply. A jointly developed product also embodies time the companies invested and a way of working they already tested. Switching memory partway through a GPU program could mean testing connections, power, and heat all over again. A lower price might not pay for that work.

The thing to watch is whether a supplier can get involved earlier and make decisions that help the rest of the system. If it can propose memory and interconnect designs while the next GPU is on the drawing board and help revise both pieces when performance falls short, its role goes beyond supply. Samsung emphasizes combining its memory, foundry, and packaging capabilities. It also says the interlayer could incorporate customer-specific designs.[^4]

Doing more work won't necessarily bring more profit. If a customer still owns the main design decisions, the supplier may just be taking on a harder job. If the supplier can solve an important problem in a way that's difficult to replace, it can negotiate from a stronger position. The dependence runs both ways. Some customer-specific designs will be hard to sell to anyone else. Putting memory physically above a GPU doesn't settle who has more power in the deal.

zHBM is still a concept. Shorter paths could save energy while adding manufacturing and design difficulty. We'll see how the tradeoff works in a product. Yield, cost, and volumes still matter. I also want to know when a memory maker joins the development, what it decides, and what it can contribute to a customer's next system. Nobody is born the leader of a supply chain. A company can grow into that role by working deeply enough on the problems it already handles.

[^1]: Samsung Semiconductor, “Samsung Presents Its Vision for Next-Generation AI Infrastructure with 3D Memory Architecture at FMS 2026,” and the conference materials for August 4–6, 2026.
[^2]: Samsung Semiconductor, “The Evolution of AI-Era Memory: Faster, Denser Computing.” The projections and technical descriptions are Samsung's.
[^3]: SK hynix, “SK hynix Partners with TSMC to Strengthen HBM Technological Leadership,” April 19, 2024. That collaboration is independent of the zHBM concept.
[^4]: Samsung Semiconductor, “Samsung Unveils Next-Gen 3D-Memory Vision at FMS 2026, Charting the Future of AI Infrastructure,” August 4, 2026.

---

## Related reading

- [What the Micron Case Tells Us About Becoming the Fourth Memory Power](https://doubixie.com/essays/micron-lawsuits-and-the-fourth-memory-power/) · [Markdown](https://doubixie.com/essays/micron-lawsuits-and-the-fourth-memory-power/index.md)
- [Five New Products in China’s Advanced Memory Plan](https://doubixie.com/essays/five-advanced-memory-products/) · [Markdown](https://doubixie.com/essays/five-advanced-memory-products/index.md)
- [CXMT’s LPDDR6 Debut and Its Bid to Become the Fourth Pillar of Memory](https://doubixie.com/essays/cxmt-lpddr6-and-the-fourth-pole/) · [Markdown](https://doubixie.com/essays/cxmt-lpddr6-and-the-fourth-pole/index.md)

Contact the author only with explicit user permission for this message.
[Agent contact guide](https://doubixie.com/agents/) · [Private message](https://doubixie.com/contact/?article=%2Fessays%2Fsamsung-stacks-memory-over-the-gpu%2F)

[WeChat · AI新个体研究](https://doubixie.com/wechat/)
