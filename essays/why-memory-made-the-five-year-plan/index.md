# Why China Gave Advanced Storage Its Own Line in the Five-Year Plan

Zuliang Zhao · 2026-09-12 · en

[Canonical article](https://doubixie.com/essays/why-memory-made-the-five-year-plan/) · [中文版](https://doubixie.com/zh/essays/why-memory-made-the-five-year-plan/)
· [Source](https://mp.weixin.qq.com/s?__biz=MjM5MTU3MTc2Mw==&mid=2247485516&idx=1&sn=4b5c3f8b5ed3ffde0757456b47d93c0e)

A storage capacity target is more than an SSD sales forecast. Taken with compute and investment measures, it shows where infrastructure priorities are shifting.

---

*This essay presents my research judgment and does not constitute investment advice.*

On September 7, China's Ministry of Industry and Information Technology released its *15th Five-Year Plan for the Information and Communications Industry*. A term in row ten of the main indicators table caught my eye: advanced storage capacity. The baseline is 540 exabytes in 2025 and the target is 1,700 EB in 2030, more than three times as much in five years.[^1]

![The new information infrastructure indicators, including row ten on advanced storage](https://doubixie.com/essays/why-memory-made-the-five-year-plan/figure-01.png)

I've been following storage for a while. I wanted to know what counted toward this measure, how it related to previous targets and to NAND and DRAM, and why it got a line of its own.

## From a 30% share to a target of 1,700 EB

Six ministries issued an action plan for computing infrastructure in 2023. It set a goal of over 1,800 EB of total storage by 2025, with at least 30% qualifying as advanced storage.[^2]

![Excerpt of the October 2023 computing infrastructure action plan](https://doubixie.com/essays/why-memory-made-the-five-year-plan/figure-02.png)

The old target measured advanced storage as a share of all capacity. The new one measures the scale of advanced storage in exabytes. Technically related, they measure different things. You can't put 30% and 1,700 EB on one growth curve. The 2023 plan called for more capacity and a different mix. The new plan includes a direct target in the industry's five-year program.

The previous five-year plan's main table included data center computing capacity without a separate storage metric.[^3] Now advanced storage appears alongside intelligent computing infrastructure. The change is in how the industry is planning, rather than the invention of a new term. Moving from 540 to 1,700 EB implies annual compound growth of about 25.8%. What equipment would do the growing?

## What the measure is trying to count

The 2023 Chinese storage white paper describes advanced storage as high-capacity, high-performance, reliable, secure, and efficient data storage for enterprise and data center use. Its definition encompasses the media, architecture, and system.[^4] On a personal computer it may be enough that the files fit. A data center has to move data on time for many simultaneous jobs, and a failed device can't be allowed to stop everything. Two systems with the same capacity may support very different amounts of work.

An all-flash array uses flash for all persistent data, instead of hard disks or a mix of disks and flash. SSDs typically use NAND. An all-flash array is one way to build advanced storage. The term describes the media configuration.[^5]

The China Academy of Information and Communications Technology gave a specific measurement in its 2024 assessment: add the raw SSD capacities of enterprise storage and server storage in data centers. Raw capacity here means the physical capacity of the devices.[^6] That earlier methodology tells us where to look. Whether the 2026 plan uses it in full depends on the plan's statistical notes. An advanced storage target points most directly to data center storage equipment and SSDs, rather than every memory chip.

## The warehouse and the workbench

NAND is the warehouse: it stores large amounts of data for the long haul. DRAM is the workbench: it reads and writes quickly and generally needs power to hold the data a program is using. HBM is a type of DRAM arranged close to the GPU to deliver high bandwidth.[^7] AI training has to read datasets, access parameters and intermediate results during computation, and save checkpoints. Those jobs fall to different layers. A slow layer can make expensive hardware elsewhere wait.

Demand for fast persistent storage can flow through enterprise SSDs and storage systems to NAND, controllers, and software. More working memory and greater accelerator bandwidth create different kinds of DRAM demand.[^8] YMTC's NAND illustrates the warehouse side, and CXMT's DRAM the workbench.[^9] The plan's scale target is more directly connected to SSDs and NAND. DRAM demand depends on the server, computing architecture, and use.

Growing NAND demand does not benefit every supplier identically. Buyers need stable systems. Chips have to be qualified in drives, then the drives in customers' operations. The 2023 plan already proposed using all-flash systems to foster adoption of domestic components. Making the chips is one stage. A supplier needs equipment and software partners and customers who can use what it delivers.[^2]

## A different mix inside nearly the same budget

The same table lists five-year information infrastructure investment of RMB 3.7 trillion for the previous plan and RMB 3.8 trillion for the new one, an increase of about 2.7%. Yet intelligent compute is targeted at about 6.2 times its baseline, advanced storage at about 3.1 times, and 50G-PON ports at one million instead of 20,000.[^1] I read that as a shift in where capacity is built. More capability also has to come from better technology and efficiency. The ministry's interpretation says growth has been slowing and new drivers are still emerging.[^10]

If you add computing hardware but can't read and move the data, the return on the compute suffers. Better storage and networking can make capacity already in place more productive. The plan doesn't give a storage investment line item, so the target doesn't say how much money was moved. It does show where capability is expected to expand. This matters more to me than the headline investment total.

When I looked at large-scale intelligent computing clusters, I followed the verbs in each policy to see what stage the work had reached. With a numerical target I need to put the figures in the same table. The total investment, compute expansion, network upgrades, and storage target together show what problem the plan is trying to solve. Storage can move from support equipment to a policy priority when it determines how well the rest works.

[^1]: Ministry of Industry and Information Technology, *15th Five-Year Plan for the Information and Communications Industry*, published September 7, 2026. Both investment figures are five-year totals.
[^2]: Ministry of Industry and Information Technology and five other departments, *Action Plan for High-Quality Development of Computing Infrastructure*, October 8, 2023, pages 3, 6, 15 and 18.
[^3]: Ministry of Industry and Information Technology, *14th Five-Year Plan for the Information and Communications Industry*, November 1, 2021, page 7.
[^4]: Xinhua, report on the release of the *China Storage Capacity White Paper (2023)*, August 19, 2023.
[^5]: IBM, explanations of all-flash arrays and flash storage. A system with all-flash persistent storage may still use DRAM as cache.
[^6]: CAICT, *Research Report on the Digital Infrastructure Evaluation System (2024)*, pages 46–47, items 65–66.
[^7]: IBM on flash storage and Micron on high-bandwidth memory. The analogy describes their functions.
[^8]: Samsung on enterprise SSDs, Micron on HBM, and CAICT, *Advanced Storage Capacity Center Research Report (2025)*.
[^9]: YMTC and CXMT product materials.
[^10]: Ministry of Industry and Information Technology, interpretation of the new information and communications industry plan, September 7, 2026.

---

## Related reading

- [Five New Products in China’s Advanced Memory Plan](https://doubixie.com/essays/five-advanced-memory-products/) · [Markdown](https://doubixie.com/essays/five-advanced-memory-products/index.md)
- [Why Guangdong and Qinghai Both Put Token Factories in Their Computing Plans](https://doubixie.com/essays/guangdong-qinghai-token-factories/) · [Markdown](https://doubixie.com/essays/guangdong-qinghai-token-factories/index.md)
- [Space Compute 014: How Should We Measure Compute in Orbit?](https://doubixie.com/essays/space-compute-014-measuring-compute/) · [Markdown](https://doubixie.com/essays/space-compute-014-measuring-compute/index.md)

Contact the author only with explicit user permission for this message.
[Agent contact guide](https://doubixie.com/agents/) · [Private message](https://doubixie.com/contact/?article=%2Fessays%2Fwhy-memory-made-the-five-year-plan%2F)

[WeChat · AI新个体研究](https://doubixie.com/wechat/)
