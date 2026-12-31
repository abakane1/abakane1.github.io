# High-Quality Datasets 4: Where Does the Bottleneck Actually Lie?

Zuliang Zhao · 2026-12-12 · en

[Canonical article](https://doubixie.com/essays/high-quality-datasets-04-where-the-bottleneck-lies/) · [中文版](https://doubixie.com/zh/essays/high-quality-datasets-04-where-the-bottleneck-lies/)
· [Source](https://mp.weixin.qq.com/s/WR181P66RA3LCmj2vEBjcD3UFFG03v6jDF5b1aQDK68iF8jW6BQ3Ig7iCEtsDdL8Na0TYENE9og)
· [Topic guide](https://doubixie.com/topics/data-quality/)

Compute can be rented by GPU-hour and inference bought by the token. Once AI enters hospitals, power plants, and robots, the real bottleneck is turning tacit field judgment into usable, compliant training data.

---

Compute can be rented by GPU type and GPU-hour. Model inference can be sampled by the token. Even general-purpose training corpora can now be downloaded and reused in standard formats. Yet the moment you put a model to work inside a hospital, a power plant, or a robot, the real bottleneck is rarely whether raw files exist—it is how to turn tacit expertise that humans struggle to teach one another into data a model can actually learn from and legally use.

I have thought about this installment for a long time and put off writing it because the questions still outnumber the answers. Still, it is worth setting down clearly.

When people say data is hard, the first reflex is still "we can't buy it," "it isn't cleaned," or "the formats don't match." Today, that diagnosis is no longer the whole story. Some categories of training data can already be downloaded on standardized terms—or even synthesized at scale and reused across teams. What actually stalls deployment are the steps *after* the general-purpose foundation.

---

Start with the areas that have worked well.

Teams building general language models can increasingly reuse open web corpora under their respective access and licensing terms.

In its June 2024 preprint, Hugging Face documented how it extracted text from 96 Common Crawl snapshots and applied rule-based filtering and deduplication to assemble FineWeb—roughly 15 trillion tokens—then trained a classifier on LLM-scored educational examples to distill the 1.3-trillion-token FineWeb-Edu subset. [1] Downstream teams can download shards directly under the ODC-By 1.0 license noted on the dataset card, subject to Common Crawl's upstream terms of use. [2]

China has built parallel foundations. According to an October 2025 National Data Administration (NDA) case release, the CCI Chinese Internet Corpus built by BAAI and partner institutions had by then open-sourced four series and seven releases totaling roughly 37 TB, spanning general web text and synthetic reasoning data. [3]

![CCI Chinese Internet Corpus long chain-of-thought synthesis workflow from the National Data Administration case release](https://doubixie.com/essays/high-quality-datasets-04-where-the-bottleneck-lies/figure-01.png)

*CCI Chinese Internet Corpus built by BAAI and partners. Original figure from the National Data Administration case release (October 10, 2025) showing the long chain-of-thought synthesis workflow. The four series, seven releases, and ~37 TB reflect cumulative figures disclosed by the submitting organization.*

Mathematical reasoning fine-tuning data has even cracked large-scale synthesis.

NVIDIA's OpenMathInstruct-2 starts from seed datasets including GSM8K and MATH training problems and uses Llama 3.1 405B Instruct to generate new problems and multiple solutions: it first screens out benchmark overlaps and paraphrases, filters seed problems against ground-truth answers, and for newly synthesized problems samples 32 candidate solutions per question using majority voting to select reference answers—ultimately releasing roughly 14 million problem–solution pairs under CC BY 4.0. [4, 5] Per the paper abstract, fine-tuning Llama 3.1 8B Base on this dataset raised its MATH score to 67.8%, 15.9 percentage points above the Llama 3.1 8B Instruct baseline (51.9%). [4]

![OpenMathInstruct-2 paper Figure 1 plotting MATH accuracy against fine-tuning dataset size](https://doubixie.com/essays/high-quality-datasets-04-where-the-bottleneck-lies/figure-02.png)

*OpenMathInstruct-2 paper Figure 1 (NVIDIA, arXiv v2, October 5, 2024). Horizontal axis: fine-tuning sample count; vertical axis: MATH accuracy. The blue curve shows models fine-tuned on OpenMathInstruct-2; the dashed line marks the Llama 3.1 8B Instruct baseline.*

Both categories scale cleanly because each has a reliable lever: web corpora lean on heuristic filtering and model-based quality classifiers, while math tasks benefit from verifiable answers—checking seed problems against ground truth and filtering synthetic ones through multi-sample voting. In general language and verifiable math, open foundations and synthetic pipelines have already eliminated massive duplicate work.

---

Step away from pure text and easily checkable answers—into factories, hospitals, or robotics labs—and the picture changes immediately.

The first reality is that a high-quality dataset is not a once-and-for-all cure-all.

Even when data is unified into a single schema and produces a strong model on one setup, changing the hardware or operating conditions can still trip the model up. Technically, this is the generalization boundary of transfer learning.

First released in October 2023, the Open X-Embodiment project brought together 21 institutions to pool over one million real-robot trajectories across 22 robot embodiments. The team standardized file formats, chose canonical camera views, harmonized image resolutions, and coarsely aligned end-effector actions into a seven-dimensional representation—yet camera angles, coordinate frames, and whether controls express absolute pose, relative deltas, or velocities still vary with the underlying hardware. The co-training mixture reported in the paper drew on nine manipulation embodiments. [6]

![Open X-Embodiment dataset overview across 22 robot embodiments](https://doubixie.com/essays/high-quality-datasets-04-where-the-bottleneck-lies/figure-03.png)

*Open X-Embodiment dataset overview (Open X-Embodiment Collaboration, Figure 1, arXiv v9, May 14, 2025). The 22 embodiments and trajectories span the full assembled dataset; the co-training subset is detailed in the text.*

The evaluation results are telling. In the paper's in-distribution evaluations, across five smaller-data domains, the co-trained RT-1-X beat the prior single-domain method in four of them. Yet on the data-rich Google Robot six-skill benchmark (RT-1 tasks), the same-architecture co-trained RT-1-X scored 73%, compared with 92% for a model trained solely on that embodiment. The larger-capacity RT-2-X—which also mixed in web vision-language data—reached 91% on the same benchmark. [6]

![Open X-Embodiment Table I comparing single-embodiment and co-trained RT-X model success rates](https://doubixie.com/essays/high-quality-datasets-04-where-the-bottleneck-lies/figure-04.png)

*Open X-Embodiment Table I (arXiv v9, May 14, 2025). The rightmost column compares single-embodiment and co-trained model success rates on the six in-distribution Google Robot skills.*

Whether cross-embodiment data helps depends on the task, the training mixture, and the model itself. If co-training can still regress inside in-distribution benchmarks, deploying onto unfamiliar machines and operating conditions in production carries even sharper risk.

Harder still than domain shift is the second choke point: translating tacit judgment that humans can barely teach each other into data a model can actually learn from.

Take clinical ultrasound. A single frame rarely settles a diagnosis; a report typically synthesizes dozens of views, and output formats differ across machines. An experienced clinician sees at a glance which plane to sweep next and which frames connect to reveal a lesion—tacit judgment that takes years of apprenticeship to pass from mentor to trainee.

Turning that judgment into model-trainable data requires painstaking engineering.

A September 2026 report from Huazhong University of Science and Technology disclosed that Wuhan Union Hospital's ultrasound vision-language foundation model, UltraUnion, was pre-trained on roughly 245 million images alongside nearly 2 million clinical reports from two years of hospital records, with specialty training such as thyroid diagnostics underway at the time of reporting. [7]

![Wuhan Union Hospital ultrasound imaging research photo from Huazhong University of Science and Technology](https://doubixie.com/essays/high-quality-datasets-04-where-the-bottleneck-lies/figure-05.png)

*Ultrasound imaging research by the Wuhan Union Hospital team. Original photo from Huazhong University of Science and Technology International Medical Center (September 3, 2026). The ~245 million images and ~2 million reports reflect two years of clinical records cited in the report; specialty training was ongoing.*

An October 2025 NDA case release further noted that the project annotated over 450,000 images through a multi-stage workflow: AI first ran preliminary screening, two physicians performed independent blind reviews, and a senior specialist arbitrated whenever the two disagreed. [8]

The sheer labor of writing expert judgment down becomes even clearer in evaluation benchmarks.

In May 2025, OpenAI released HealthBench, a medical dialogue benchmark built to evaluate how models respond in clinical conversations. It consists of 5,000 single- or multi-turn clinical scenarios graded against 48,562 distinct rubric criteria written by 262 physicians with clinical experience—most authored specifically for individual cases, alongside 34 physician-validated consensus criteria reused across cases. [9, 10]

Those rubrics specify whether the model asked the follow-up question that changes clinical judgment and exactly how many points to deduct if a critical caveat is omitted. Physicians set every weight; the team continuously audited physician annotations and filtered out subpar graders before letting a model grader score responses against the rubrics. [10] Raw scans can be delivered in a standard file format, but when it comes to a specific disease, someone who genuinely knows that disease still has to spell out the decision criteria line by line.

![HealthBench Figure 1 rubric evaluation panel excerpt](https://doubixie.com/essays/high-quality-datasets-04-where-the-bottleneck-lies/figure-06.png)

*Excerpt from HealthBench Figure 1 grading panel (OpenAI, May 2025). Left: rubric criterion; middle: point weight; right: whether the sample response satisfies the criterion.*

Even after you painstakingly assemble a batch of hard-won domain expertise, putting it into a model drops you straight into an awkward gap.

Fine-tuning or retraining the model directly is no light lift—whether a small set of examples moves the needle depends on the target task, base model capability, and fine-tuning method. If coverage is patchy or data ratios are off, a few hundred prized examples may barely shift performance—or worse, degrade the model's general capabilities.

What if you step back, leave the weights untouched, and bolt on a retrieval-augmented knowledge base (RAG)? For looking up regulations or checking part numbers, retrieval works nicely. In day-to-day operational judgment, friction appears quickly: every query requires searching an index, pulling snippets, and stuffing them into the prompt without the model ever internalizing that judgment. Beyond the extra retrieval overhead, accuracy hinges on whether the retriever grabbed the right passage—and whether the underlying document ever wrote down real field judgment in the first place.

Compute is rentable, models are callable, and files are piling up—yet everything jams in the middle: how do you build a dataset whose scale you can afford, whose lessons a model can actually absorb, and whose usage clears compliance?

---

None of this means the industry is empty-handed. Looking across public cases where datasets actually entered real models, front-running institutions have carved out four practical paths.

**First, stop building from zero in silos—pool what can be shared.** For general text foundations, start from licensed open corpora like FineWeb or CCI rather than recrawling the web alone. In verticals like healthcare where no single institution has enough volume, let a coordinating body pool dozens of sites together.

An NDA case compilation details how Shanghai Shenkang Hospital Development Center aggregated CT, MR, and DR imaging from 37 tertiary hospitals in Shanghai across 24 disease categories—cleaning, de-identifying, and running "dual-annotation plus single-review" quality control to build 460,000 training cases and 44,000 gold-standard test cases. The official case lists model validations including automatic radiotherapy target contouring, coronary blood flow computation, intelligent pulmonary embolism triage, and early breast cancer screening. [11, 12]

![Shanghai Shenkang medical imaging dataset case pages from the National Data Administration compilation](https://doubixie.com/essays/high-quality-datasets-04-where-the-bottleneck-lies/figure-07.png)

*Shanghai Shenkang medical imaging case. Excerpted across pages 1–2 of the National Data Administration case compilation, reposted by the Shanghai Urban Digital Transformation Application Promotion Center on April 14, 2026. Training and gold-standard test counts are measured in cases; figures and authorization mechanisms reflect project disclosures.*

**Second, stop spending expert hours on routine labeling—let machines do the rough work and reserve humans for the hardest slices.** Because stuffing everything into training is expensive while pure retrieval hits recall and latency ceilings, teams increasingly split the workload: keep fast-changing rules and facts in retrieval, and fold core judgment into training or evaluation. Operationally, machines run initial filtering and pre-labeling to clear the bulk of routine cases, leaving human reviewers—and senior specialists—to focus on ambiguous, error-prone hard cases.

In a November 2025 NDA case submitted by Nanjing Nanzi Information Technology Co., Ltd. for China Huadian, coverage spans over 150 wind, solar, hydro, and thermal power generation scenarios, with the submitter disclosing over 4 million annotated images plus a separate acoustic-signature dataset for large rotating machinery used for inspection, safety control, and multimodal fine-tuning. [13]

![China Huadian power-generation smart inspection and safety dataset architecture](https://doubixie.com/essays/high-quality-datasets-04-where-the-bottleneck-lies/figure-08.png)

*China Huadian smart power-generation inspection and safety-control dataset architecture. Original figure from the NDA case release (November 11, 2025), submitted by Nanjing Nanzi Information Technology Co., Ltd. Over 4 million refers to annotated images; acoustic data is counted separately.*

The sharpest design choice in that workflow is not piling up endless normal inspection photos—it is running a large model and a small model side by side on the same batch to flag cases where the small model hesitates, then pairing real fault events to enrich rare defects like cracks, damage, and oil leaks while fusing acoustic signatures and domain knowledge in multimodal workflows. [13] Wuhan Union's loop—AI pre-screening, two blind physician reviews, expert arbitration on disagreements—follows the same principle. [8]

**Third, wherever answers are verifiable or filterable by rules and consensus voting, let machines synthesize and screen at scale.** As in OpenMathInstruct-2, seeding a strong model with curated problems, generating new variants and candidate solutions, and filtering via ground-truth checks or majority voting sharply compresses human labor. [4]

**Fourth, when sensitive data cannot leave the premises, stop trying to package and ship it—bring the model to the data instead.** Hospital scans and industrial production logs carry tight privacy and compliance constraints that require clear authorization before use. Shanghai Shenkang's approach flips delivery: build online sandboxes, offline secure zones, and audit trails on a shared training platform so authorized models enter a governed environment to train on imaging while raw scans stay inside their designated boundary. [11, 12]

---

Even across these leading public cases, three unresolved hurdles still separate today's reality from using high-quality data as smoothly as renting compute or calling a model API.

First, outside verifiable domains like math and code, turning tacit judgment into datasets still looks much like a craft workshop. Leading organizations have forged internal labeling standards and governance workflows, yet none of these public cases demonstrate a low-cost, repeatable assembly line that runs without scarce hybrid talent fluent in both the domain and ML engineering.

Second, the commercial loop for continuously feeding *new* hard cases has not closed. Public grants and industry anchor firms can grit their teeth and fund version one. Once deployed, however, models constantly run into new equipment, new defect modes, and new edge conditions. After project sign-off, who pays year after year to keep domain specialists auditing mistakes and maintaining fresh versions? None of the public cases above disclose long-term budgets, ongoing payers, or renewal rates.

Third, once a model trains inside a governed domain, there is still no settled accounting rule for splitting the upside. Secure sandboxes provide an authorized training room, yet these public disclosures do not explain how the resulting trained model exits the domain, how value is shared among participants, or how repeatable pricing works at scale.

Once compute standardizes and models commoditize, the real bottleneck in high-quality data is never as simple as scrubbing legacy files and hanging them in a catalog.

And visibly, it is hard, unglamorous work.

Making a model perform reliably inside a hospital, a power plant, or a robot ultimately comes down to who closes the loop on three things: translating the hardest field judgment, sustaining a pipeline of new hard cases, and settling clear, fair delivery rules.

The road is long—walking it is the only way there.

*Earlier in this series: [High-Quality Datasets 1](https://doubixie.com/essays/high-quality-datasets-01-four-distinctions/) · [High-Quality Datasets 2](https://doubixie.com/essays/high-quality-datasets-02-transformation/) · [High-Quality Datasets 3](https://doubixie.com/essays/high-quality-datasets-03-who-decides/).*

## Sources

1. Hugging Face (Guilherme Penedo et al.), *The FineWeb Datasets: Decanting the Web for the Finest Text Data at Scale*, arXiv 2406.17557, June 25, 2024. https://arxiv.org/html/2406.17557
2. Hugging Face, FineWeb official dataset card (ODC-By 1.0 license, updates, and Common Crawl terms). https://huggingface.co/datasets/HuggingFaceFW/fineweb
3. National Data Administration, High-Quality Dataset Typical Case: BAAI et al. CCI Chinese Internet Corpus (submitter disclosure), October 10, 2025. https://www.nda.gov.cn/sjj/ywpd/szkjyjcss/1010/20251010184420955142789_pc.html
4. NVIDIA (Shubham Toshniwal et al.), *OpenMathInstruct-2: Accelerating AI for Math with Massive Open-Source Instruction Data*, ICLR 2025 (arXiv 2410.01560, October 2, 2024). https://arxiv.org/html/2410.01560
5. NVIDIA, OpenMathInstruct-2 official dataset card (CC BY 4.0 license and scale details). https://huggingface.co/datasets/nvidia/OpenMathInstruct-2
6. Open X-Embodiment Collaboration, *Open X-Embodiment: Robotic Learning Datasets and RT-X Models*, arXiv 2310.08864 v9 (first posted October 13, 2023; updated May 14, 2025). https://arxiv.org/html/2310.08864v9
7. International Medical Center, Huazhong University of Science and Technology, Public report on UltraUnion ultrasound vision-language foundation model and training data (participating institution disclosure), September 3, 2026. https://imc.hust.edu.cn/info/1015/1863.htm
8. National Data Administration, Typical Case: Wuhan Union Hospital Ultrasound High-Quality Dataset and Foundation Model (submitter disclosure), October 21, 2025. https://www.nda.gov.cn/sjj/ywpd/szkjyjcss/1021/20251021105526062661762_pc.html
9. OpenAI, "Introducing HealthBench," May 12, 2025. https://openai.com/index/healthbench/
10. OpenAI (Rahul K. Arora et al.), *HealthBench: Evaluating Large Language Models Towards Improved Human Health*, technical paper, May 2025. https://cdn.openai.com/pdf/bd7a39d5-9e9f-47b3-903c-8b847ca650c7/healthbench_paper.pdf
11. National Data Administration, Healthcare High-Quality Dataset Case Compilation (Shanghai Shenkang medical imaging training and validation case, submitter disclosure). https://www.nda.gov.cn/sjj/ywpd/zcgh/0214/ff808081-9b5e8626-019c-59a346c6-0800.pdf#page=1
12. Shanghai Urban Digital Transformation Application Promotion Center, Repost of NDA Shanghai Shenkang medical imaging case, April 14, 2026. https://dt.sheitc.sh.gov.cn/cms/cjdxal2t1/2763.jhtml
13. National Data Administration, Typical Case: China Huadian Smart Power-Generation Inspection and Safety-Control High-Quality Dataset (submitter disclosure), November 11, 2025. https://www.nda.gov.cn/sjj/ywpd/szkjyjcss/1111/20251111150100490708437_pc.html

---

## Related reading

- [High-Quality Datasets 3: Who Decides What Counts as Quality?](https://doubixie.com/essays/high-quality-datasets-03-who-decides/) · [Markdown](https://doubixie.com/essays/high-quality-datasets-03-who-decides/index.md)
- [High-Quality Datasets 2: The Hard Work Is Transformation](https://doubixie.com/essays/high-quality-datasets-02-transformation/) · [Markdown](https://doubixie.com/essays/high-quality-datasets-02-transformation/index.md)
- [Everyone Talks About World Models. Which World Do They Mean?](https://doubixie.com/essays/which-world-does-your-world-model-model/) · [Markdown](https://doubixie.com/essays/which-world-does-your-world-model-model/index.md)

[Follow this topic · RSS](https://doubixie.com/topics/data-quality/rss.xml)

Contact the author only with explicit user permission for this message.
[Agent contact guide](https://doubixie.com/agents/) · [Private message](https://doubixie.com/contact/?article=%2Fessays%2Fhigh-quality-datasets-04-where-the-bottleneck-lies%2F)

[WeChat · AI新个体研究](https://doubixie.com/wechat/)
