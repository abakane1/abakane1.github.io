# What Farming Taught Me About H200s and Compute Networks

Zuliang Zhao · 2026-05-19 · en

[Canonical article](https://doubixie.com/essays/farming-h200-and-the-compute-grid/) · [中文版](https://doubixie.com/zh/essays/farming-h200-and-the-compute-grid/)
· [Source](https://mp.weixin.qq.com/s?__biz=MjM5MTU3MTc2Mw==&mid=2247484036&idx=1&sn=921a69e7f243ac4a56d7c1e19a038d63)

The difference between breeding a seed and growing it in the field is a way to understand training, inference, and GPU demand.

---

Another headline about NVIDIA’s H200 crossed my screen. A Chinese retailer had briefly listed the chip and pulled it again. The story seemed to get close to a conclusion and then stop. I’d just spent part of the evening reading about soybeans. It gave me another way to think about the chip.

![Reporting on the H200 discussions, as reproduced in the WeChat original.](https://doubixie.com/essays/farming-h200-and-the-compute-grid/figure-02.jpg)

*Reporting on the H200 discussions, as reproduced in the WeChat original.*

## Breeding and growing are different kinds of work

Plant breeders select and cross varieties in carefully controlled conditions over years. Once a seed is ready, farmers grow it at scale in the right soil, climate, and water conditions. They usually don’t need a top research laboratory in every field. Model training is like breeding in that sense. An estimate reported by SemiAnalysis put GPT-4’s training at about 25,000 NVIDIA A100s for 90 to 100 days. That is an expensive, highly controlled undertaking.

Inference is closer to field production. A model has been trained. People want it to answer questions, make images, or run agents. They need enough memory bandwidth and throughput to run it reliably. Epoch AI estimated that pretraining accounted for 90–99 percent of training compute. My working assumption is that most businesses need to fine-tune and run models, often in smaller computing centers, rather than run a frontier training program.

In agronomy there’s a term for how the same variety can perform differently in different settings: **genotype by environment interaction**. A heat-sensitive variety might be improved through breeding. A grower might make it work by planting in a cooler place. The seed is the same and the result can be different.

An AI model still has its own limits. Inference performance also depends on the system around it. DeepSeek V4 is an example I was thinking about. The surrounding serving environment can get a lot from a model without changing its training. That is part of why inference makes different hardware choices possible.

## What matters at system scale

Industry estimates put the Huawei Ascend 910C at around 800 TFLOPS per device in FP16, about 80 percent of the H100 figure used in the original. Huawei’s CloudMatrix 384 instead connects 384 accelerators into a large optical system. The comparison cited reported 300 dense BF16 PFLOPS, about 1.7 times the NVIDIA GB200 NVL72, with 3.6 times the memory capacity and 2.1 times the bandwidth. The trade-off was power, around four times as high. Those are system figures in specific configurations.

Ren Zhengfei has described making up for some single-chip limitations through system and mathematical design. The approach had signs of use. Zhipu reported day-zero deployment of GLM-5.1 on Ascend with a throughput improvement of 30 percent. Trade reporting put purchases of Ascend 950PR by Alibaba, ByteDance, and Tencent above 460,000 units combined. These examples explain the value of a system that can do enough of the work.

## The H200 sits between two needs

The H200 is a capable Hopper chip. It has 141 GB of HBM3e, 4.8 TB/s of memory bandwidth, and about 4 PFLOPS of peak FP8 compute. The comparison in this article put it at about six times the H20 on the cited measure. The difficulty is where it fits.

In December 2025, Trump said he would allow H200 exports to China on the condition that the United States receive 25 percent of sales revenue. Trade sources quoted roughly $27,000 for Chinese customers, or about $34,000 with a 25 percent surcharge. The exact way the surcharge would be implemented was still unsettled. Lawmakers proposed additional export restrictions through the SAFE Chips Act. The proposal and the changing restrictions add risk to a supply decision.

For leading-edge training, NVIDIA’s newer Blackwell Ultra B300 offered 288 GB of HBM3e and a cited sparse FP4 rating around 14 PFLOPS. Those figures use different numerical formats and describe different choices. For inference, a domestic cluster may be able to serve the workload even with weaker individual chips. The H200 therefore faces pressure from both sides.

## The field still needs breeders

Why were people still chasing B300 systems as reported prices rose from roughly RMB 4 million to RMB 7 million? The frontier experiments didn’t stop. The largest labs still want the strongest equipment they can get. The original discussed reports of ByteDance raising capital spending above RMB 200 billion, Alibaba expecting to go well beyond RMB 380 billion, and Tencent looking to use more domestic accelerators while retaining high-end GPUs. That is a different set of demands from the ones at a typical company.

What many businesses need is stable, affordable inference to operate a model that already exists. I think that’s the main job of a compute network: put the right resources within reach of the people who want to use them.

![A report on computing networks as part of China’s planned infrastructure.](https://doubixie.com/essays/farming-h200-and-the-compute-grid/figure-03.png)

*A report on computing networks as part of China’s planned infrastructure.*

## Sources in the original

1. [Tom’s Hardware on Trump’s May 15, 2026 H200 remarks](https://www.tomshardware.com/tech-industry/trump-says-china-is-blocking-h200-purchases)
2. [Reuters on B300 server pricing, April 30, 2026](https://www.reuters.com/world/china/prices-nvidias-b300-server-1-million-china-us-curbs-sources-say-2026-04-30/)
3. [Report relaying the SemiAnalysis estimate of GPT-4 training](https://medium.com/@daniellefranca96/gpt4-all-details-leaked-48fa20f9a4a)
4. [Report on Meta’s Llama 3 training infrastructure](https://www.tomshardware.com/tech-industry/artificial-intelligence/faulty-nvidia-h100-gpus-and-hbm3-memory-caused-half-of-the-failures-during-llama-3-training-one-failure-every-three-hours-for-metas-16384-gpu-training-cluster)
5. [Epoch AI on compute estimates](https://epochai.substack.com/p/three-issues-undermining-compute)
6. [21st Century Business Herald, April 24, 2026](https://www.21jingji.com/article/20260424/herald/6ffc43ea8f254da0a65360a6248c8ed0.html)
7. [ScienceNet, April 25, 2026](https://news.sciencenet.cn/htmlnews/2026/4/563673.shtm)
8. 36Kr’s account of Lennart Heim’s Ascend analysis, December 2025.
9. [EE Times China on CloudMatrix](https://www.eet-china.com/mp/a409184.html) and [industry research PDF](https://pdf.dfcfw.com/pdf/H3_AP202504291664578922_1.pdf).
10. [Sina Finance, April 2026](https://finance.sina.com.cn/tech/digi/2026-04-09/doc-inhtvfcw1416827.shtml)
11. [Huxiu, “DeepSeek Doesn’t Need to Be the Strongest Forever”](https://www.huxiu.com/article/4854229.html)
12. [AllBright Law analysis](https://www.allbrightlaw.com/CN/10475/db01f7a092c346.aspx) and [Caixin reporting](https://m.caixin.com/m/2025-05-14/102319556.html).
13. [NVIDIA H200 data sheet, hosted by Taiga Cloud](https://taigacloud.com/hubfs/H200-DataSheet_v3.pdf)
14. 36Kr’s coverage of estimates from the Institute for Progress.
15. [International Electronic Business on H200 export pricing](https://www.esmchina.com/news/13734.html)
16. [TrendForce on the proposed 30-month restrictions](https://www.trendforce.com/news/2025/12/05/news-us-lawmakers-seek-30-month-ban-on-advanced-ai-chips-to-china-hitting-nvidia-h200-and-blackwell/) and [House Foreign Affairs Committee bill announcement](https://democrats-foreignaffairs.house.gov/2025/12/meeks-introduces-bill-to-block-sales-of-advanced-ai-chips-to-china).

---

## Related reading

- [Space Compute 017: Orbital Computing Gets a Storage Product Line](https://doubixie.com/essays/space-compute-017-storage-product-lines/) · [Markdown](https://doubixie.com/essays/space-compute-017-storage-product-lines/index.md)
- [Space Compute 011: Why Tesla and SpaceX Are Considering a Merger](https://doubixie.com/essays/space-compute-011-tesla-spacex-merger/) · [Markdown](https://doubixie.com/essays/space-compute-011-tesla-spacex-merger/index.md)
- [Semiconductors First, Software Next](https://doubixie.com/notes/semiconductors-first-software-next/) · [Markdown](https://doubixie.com/notes/semiconductors-first-software-next/index.md)

Contact the author only with explicit user permission for this message.
[Agent contact guide](https://doubixie.com/agents/) · [Private message](https://doubixie.com/contact/?article=%2Fessays%2Ffarming-h200-and-the-compute-grid%2F)

[WeChat · AI新个体研究](https://doubixie.com/wechat/)
