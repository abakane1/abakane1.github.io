# NVIDIA Is Bringing Three Central-Bank Functions to Compute

Zuliang Zhao · 2026-08-14 · en

[Canonical article](https://doubixie.com/essays/nvidia-compute-credit/) · [中文版](https://doubixie.com/zh/essays/nvidia-compute-credit/)
· [Source](https://mp.weixin.qq.com/s/s-SUSRr1QkCPah0R-q-upw)

The proposed financing gives NVIDIA a role in defining compute collateral, steering credit, and supporting residual value.

---

On August 10, NVIDIA announced work with Apollo, BlackRock, Blackstone, Brookfield, Goldman Sachs, and KKR on platforms that aim to mobilize more than $500 billion in third-party capital for AI infrastructure. The parties had signed memoranda. The definitive agreements were still ahead, and lenders would assess projects individually. [1]

At first it sounded like a way to help customers with the cost of GPUs. Then I read that Goldman Sachs was looking forward to a credit market underpinned by NVIDIA compute. The lenders would assess the equipment, leases, and future income of an AI factory as a basis for credit. NVIDIA would help shape the conditions under which compute could be financed.

Three questions follow. What counts as collateral? Who gets the money? Who takes the loss if the collateral falls in value?

## What can you pledge?

Lenders know how to value land, buildings, power infrastructure, and long leases. A GPU is trickier. H100s were still depreciating when Blackwell started shipping. Customers were still waiting for Blackwell when Rubin entered the next round of plans. What can a lender sell five years from now, and to whom?

NVIDIA asks lenders to look at the whole AI factory: GPUs, networking, CUDA, the system software and frameworks, and the developer and customer ecosystem. When one training run ends, a different model can use the capacity. When training weakens, inference can pick up some of the slack. If an operator fails, the facility can serve another one.

The company's announcement calls this capacity *fungible* and *transferable*. Lenders want to know that someone will take it over if the first borrower can't repay. There has to be enough of a secondary market for the assets to retain value. [1]

NVIDIA pointed to the A100, launched in 2020 and still used six years later for training, fine-tuning, inference, and high-performance computing. Some customers were still signing multi-year contracts. It also cited figures that put one-year H100 rental rates at about $1.70 per GPU-hour in October 2025 and $2.35 in March 2026. That is evidence of demand for some older GPUs. Future rates and residual values will still vary. NVIDIA has to persuade the market each year that the new generation is better, while giving lenders reason to believe the old one will still have work. [2]

## Who gets credit?

The proposed platforms serve NVIDIA's ecosystem, including labs, companies, and cloud providers building DSX AI factories. They bring financing to a cloud operator that already has customers, power, and a site but needs money to buy its GPUs. Lenders will do their own checks on debt service, expected utilization, and end demand. NVIDIA supplies the technical design and explains how the equipment could retain value. [1]

If a lender finances the factory, the operator buys NVIDIA equipment and earns revenue from compute and tokens. That revenue services the debt. A record of repayment and equipment with some resale value can support the next round. A borrower with the same equity as before can build more today when lenders recognize the equipment and cash flow as security.

NVIDIA used to decide how much hardware to supply and who got it first. It is starting to influence which projects have an easier time finding the capital to buy it.

## Who absorbs a fall in value?

Customers can default and GPU rents can fall. A new generation can shorten the economic life of existing equipment. In a separate article, Jensen Huang described possible case-by-case residual-value support of up to 25%. That figure was absent from the formal announcement. The plan did not promise a blanket guarantee for the proposed financing volume. It introduced another party that could take part of the loss when specific projects were underwritten. [2]

NVIDIA had already described a credit-support and revenue-sharing model for cloud providers on July 1. It can sell the infrastructure, help an operator finance it, and take part of the revenue that the supported compute earns. If a lender needs more confidence in the asset, NVIDIA may put some of its own credit behind it. Separate financings were already bringing private capital into data-center deals, as Apollo's Valor and xAI transaction illustrates. [3, 4]

## What NVIDIA gets

A new factory buys GPUs, networking, system software, and an architecture designed around CUDA. Once it's running, changing hardware or platforms carries costs. Revenue sharing can give NVIDIA continuing income from compute, and some relationships can add equity exposure. The next financing round can then bring demand for another batch of infrastructure.

NVIDIA doesn't need to provide the proposed $500 billion itself for the plan to help it. Outside capital can expand what its customers can afford to buy. That makes access to credit almost as consequential as access to chips.

## The limits of the central-bank comparison

The resemblance I see is in those three functions: defining what can be financed, influencing where liquidity goes, and potentially providing support when an asset underperforms. NVIDIA has no power to issue currency or set policy rates. Each lender can refuse a project, and it can change how it values the equipment. The announced target is a long-term ambition for outside capital.

Strong end demand could make the loop work. Finance more capacity, bring per-token costs down, serve more applications, repay the debt, and finance more capacity again. If revenue from AI services lags construction, buyers may depend on further financing to purchase GPUs. The vendor can book a sale while the operator, lender, and anyone providing support carry the risk.

When rents fall or a borrower fails, the lender will ask what the equipment is worth and who is willing to take it. How NVIDIA responds then will tell us more about the comparison than a financing announcement made while capital is easy to find.

## Sources

1. NVIDIA, [Financing platforms with six outside capital partners](https://nvidianews.nvidia.com/news/nvidia-partners-with-apollo-blackrock-blackstone-brookfield-goldman-sachs-and-kkr-to-establish-ai-compute-infrastructure-financing-platforms-to-mobilize-over-500-billion-of-third-party-capital), August 10, 2026.
2. Jensen Huang, “NVIDIA AI Factory Compute Is Becoming an Investable Asset Class,” August 10, 2026.
3. NVIDIA, [NVIDIA Unlocks AI Compute at Scale, Inviting Partners to Power the AI Infrastructure Buildout](https://blogs.nvidia.com/blog/nvidia-unlocks-ai-compute-at-scale-capital-partners-to-power-ai-infrastructure-buildout/), July 1, 2026.
4. Apollo, [Valor and xAI data-center capital transaction](https://ir.apollo.com/news-events/press-releases/detail/599/apollo-backs-5-4-billion-valor-and-xai-data-center-compute), January 7, 2026.

---

## Related reading

- [NVIDIA Is Bringing Three Central-Bank Functions to Compute](https://doubixie.com/notes/nvidia-compute-credit-note/) · [Markdown](https://doubixie.com/notes/nvidia-compute-credit-note/index.md)
- [How Wide Is the Compute Gap in the US–China AI Kitchen?](https://doubixie.com/notes/us-china-ai-compute-kitchen-firepower/) · [Markdown](https://doubixie.com/notes/us-china-ai-compute-kitchen-firepower/index.md)
- [What Would You Do After the Founder Leaves?](https://doubixie.com/notes/what-would-you-do-after-the-founder-leaves/) · [Markdown](https://doubixie.com/notes/what-would-you-do-after-the-founder-leaves/index.md)

Contact the author only with explicit user permission for this message.
[Agent contact guide](https://doubixie.com/agents/) · [Private message](https://doubixie.com/contact/?article=%2Fessays%2Fnvidia-compute-credit%2F)

[WeChat · AI新个体研究](https://doubixie.com/wechat/)
