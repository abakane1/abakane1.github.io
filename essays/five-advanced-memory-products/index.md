# Five New Products in China’s Advanced Memory Plan

Zuliang Zhao · 2026-09-20 · en

[Canonical article](https://doubixie.com/essays/five-advanced-memory-products/) · [中文版](https://doubixie.com/zh/essays/five-advanced-memory-products/)
· [Source](https://mp.weixin.qq.com/s?__biz=MjM5MTU3MTc2Mw==&mid=2247485608&idx=1&sn=212598820084deea212f84d2232abf72)

HBM, HBF, and three nonvolatile memory approaches point to different problems where computing meets storage.

---

My last piece on advanced storage looked at China's communications industry plan. The same term appears in a different document, the *15th Five-Year Plan for the Electronic Information Manufacturing Industry*. Its storage section calls for better distributed and hyperconverged systems and hierarchical architectures and protocols, breakthroughs in tiering, data sparsity, and key-value caching, and research on five products: high-bandwidth flash, high-bandwidth memory, ferroelectric memory, resistive memory, and magnetoelectric memory.[^1] I've already discussed HBM in the piece on Samsung stacking memory over a GPU[^2]. The one-letter difference of HBF is where I want to start.

## High-bandwidth flash moves closer to compute

HBF starts with NAND, the familiar medium in an SSD. The question is whether the data in a large, comparatively cheap warehouse can get to the expensive workbench faster. Inference gives it a possible entry point. Model parameters are read repeatedly while generating a response. Other data changes as the model works. A key-value cache saves intermediate context to avoid recomputation, grows as the context expands, and is read and appended to during generation.[^3] These two kinds of data make different demands on storage.

HBF targets large, mostly read-only sets of parameters. It tries to retain NAND's advantages in capacity and cost while improving parallelism, stacking, and connections to the compute chip. Sandisk positions it as a complement to HBM.[^4] If the idea works, a system could keep more weights in flash and reserve high-speed memory for data that needs it. The allocation depends on the model and system. HBF is trying to feed a processor directly rather than simply act as a higher-speed SSD, so interfaces, scheduling, and software need to be designed alongside it. SK hynix and Sandisk announced their first specification in August. That's progress toward an interface and an ecosystem, while commercial deployment at scale is still a separate step.[^5]

## Ferroelectric memory remembers after losing power

Ferroelectric memory uses the polarization of a material. Imagine small arrows that an electric field can flip to represent zero or one. They hold their state when the field is removed. A meter logging readings or an industrial device saving critical state may perform many small writes and need to keep them through a power cut. Infineon already sells conventional F-RAM for applications like these.[^6]

Affordable, high-density storage takes further work. Researchers can put a ferroelectric material in a transistor or stack cells, both of which introduce manufacturing questions. Imec reported work on ferroelectric capacitors and vertical FeFETs in 2026 as research.[^7] Finding a material that can store a bit and making affordable devices that store billions of bits are separate engineering problems.

## Resistive memory holds a change in resistance

RRAM, also called ReRAM, represents data as high and low resistance states. In a common implementation, an applied voltage forms or breaks a conductive path in the material. Measuring the resistance tells you which state was saved.[^8] TSMC's 2024 annual report says its 40 nm, 28 nm, and 22 nm RRAM processes went into volume production for embedded uses such as the Internet of Things.[^9]

The device can also play a part in computing inside memory. Use conductance for a weight, apply a voltage, and use the resulting currents for some multiply–accumulate operations. Distinguishing two states is easier than holding enough precision and controlling interference across a large array of variable devices.[^10] Commercial digital memory is an important milestone. Reliable analog computation has its own tests to pass.

## Magnetoelectric memory covers several ideas

MRAM reads the different resistance of magnetic layers aligned in different directions. Everspin says IBM used its commercial STT-MRAM in FlashCore Module 4 to protect critical data in a power failure.[^11] That's an example of magnetic memory doing a particular job at commercial scale.

Magnetoelectric coupling in the narrower sense concerns how electricity and magnetism interact. One line of research uses an electric field to control a magnetic state and potentially write it with less energy. Spin-orbit-torque MRAM also has a distinct write structure and its own reliability and manufacturing challenges.[^12] The plan doesn't specify its definition of magnetoelectric memory. It makes these routes worth following, while the IBM product demonstrates one particular technology.

## Design the storage, compute, and model together

The plan's idea of using storage to strengthen computing or take on some of its work stands out. In my view, if pretraining gains begin to level off, post-training, inference, and real applications will matter more to competition. Training discussion focuses on how much compute a larger model needs. Inference raises questions such as how many simultaneous users an installation can serve, how long it takes to read a long document, and how much energy and money an answer costs.

Prefill can process many tokens in parallel and often puts more pressure on computation. Generation, especially in small batches, often depends on how fast data can reach the processor. Longer contexts and more users put more pressure on capacity and cache traffic.[^3] A chip's peak computing figure gives only one piece of the picture.

Commercial success abroad shows that an approach can work under some conditions. Domestic manufacturing, steady supply, and keeping equipment and materials available for upgrades are separate questions. New tasks and data access patterns give us a chance to change the way models, compute, and memory fit together. Can we design an inference system around what we can supply and what users need? I want to see domestic memory, computing hardware, and Chinese models define that system together.

[^1]: Ministry of Industry and Information Technology and National Development and Reform Commission, [15th Five-Year Plan for the Electronic Information Manufacturing Industry, Box 4 item 2](https://jxt.hubei.gov.cn/bmdt/rdjj/202609/t20260915_6013920.shtml), issued September 10, 2026.
[^2]: [Original article on Samsung's zHBM concept, September 3, 2026](https://mp.weixin.qq.com/s/9oYBcXt8pkH8T9AU4BF04A).
[^3]: NVIDIA, [inference optimization techniques](https://developer.nvidia.com/blog/mastering-llm-techniques-inference-optimization/) and [KV caching for long contexts and large batches](https://developer.nvidia.com/blog/optimizing-inference-for-long-context-and-large-batch-sizes-with-nvfp4-kv-cache/). The bottleneck depends on model architecture, batch size, context, cache hits, and the hardware.
[^4]: Sandisk, [“Memory-Centric AI,” 2025](https://www.sandisk.com/company/newsroom/blogs/2025/memory-centric-ai).
[^5]: SK hynix, [initial HBF specification announcement, August 4, 2026](https://news.skhynix.com/en/hbf-at-fms-2026/).
[^6]: Infineon, [how F-RAM works](https://www.infineon.com/knowledge-centre/what-is-f-ram-ferroelectric-ram) and [F-RAM products](https://www.infineon.com/products/memories/f-ram-ferroelectric-ram).
[^7]: Imec, [research update, June 17, 2026](https://www.imec-int.com/en/press/imec-achieves-breakthroughs-ferroelectric-memory-research-next-generation-memory-solutions).
[^8]: Weebit Nano, [one implementation of ReRAM](https://www.weebit-nano.com/faq/how-does-weebit-reram-rram-work/).
[^9]: TSMC, [2024 annual report, page 104](https://investor.tsmc.com/static/annualReports/2024/english/ebook/files/basic-html/page104.html).
[^10]: IBM, [study of update disturbance in analog ReRAM arrays](https://research.ibm.com/publications/update-disturbance-resilient-analog-reram-crossbar-arrays-for-in-memory-deep-learning-accelerators) and [Analog AI research project](https://research.ibm.com/projects/analog-ai).
[^11]: Everspin, [2025 Form 10-K](https://www.sec.gov/Archives/edgar/data/1438423/000162828026014733/mram-20251231.htm) and [IBM FCM4 adoption announcement, April 30, 2024](https://investor.everspin.com/news-releases/news-release-details/next-generation-ibm-flashcore-modules-feature-everspins-persyst). The 1 Gb figure is in bits.
[^12]: [TSMC MRAM research](https://research.tsmc.com/page/mram/1.html), [imec's SOT-MRAM work](https://www.imec-int.com/en/articles/bringing-sot-mram-technology-closer-last-level-cache-memory-specifications), and [Acta Physica Sinica on electric-field control of magnetism and magnetic tunnel junctions](https://www.cpsjournals.cn/article/doi/10.7498/aps.75.20251656).

*The Chinese edition also cites [OpenAI’s o1 results](https://openai.com/index/learning-to-reason-with-llms/) as an example of gains from reinforcement learning during training and more compute during inference. The assessment of pretraining is my own.*

---

## Related reading

- [What the Micron Case Tells Us About Becoming the Fourth Memory Power](https://doubixie.com/essays/micron-lawsuits-and-the-fourth-memory-power/) · [Markdown](https://doubixie.com/essays/micron-lawsuits-and-the-fourth-memory-power/index.md)
- [Why China Gave Advanced Storage Its Own Line in the Five-Year Plan](https://doubixie.com/essays/why-memory-made-the-five-year-plan/) · [Markdown](https://doubixie.com/essays/why-memory-made-the-five-year-plan/index.md)
- [Samsung Stacks Memory Over the GPU](https://doubixie.com/essays/samsung-stacks-memory-over-the-gpu/) · [Markdown](https://doubixie.com/essays/samsung-stacks-memory-over-the-gpu/index.md)

Contact the author only with explicit user permission for this message.
[Agent contact guide](https://doubixie.com/agents/) · [Private message](https://doubixie.com/contact/?article=%2Fessays%2Ffive-advanced-memory-products%2F)

[WeChat · AI新个体研究](https://doubixie.com/wechat/)
