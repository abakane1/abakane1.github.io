# High-Quality Datasets 1: Four Distinctions Worth Making

Zuliang Zhao · 2026-07-30 · en

[Canonical article](https://doubixie.com/essays/high-quality-datasets-01-four-distinctions/) · [中文版](https://doubixie.com/zh/essays/high-quality-datasets-01-four-distinctions/)
· [Source](https://mp.weixin.qq.com/s/tCPoX1sdzuYZPsAz2vk9IA)
· [Topic guide](https://doubixie.com/topics/data-quality/)

ImageNet illustrates one valuable kind of dataset. An industry also needs data organized around specific work and improved through feedback.

---

When I first heard the phrase “high-quality dataset,” I thought of ImageNet. Fei-Fei Li’s team gathered more than 14 million images across more than 20,000 categories. Its recognition challenge became a benchmark for computer vision. AlexNet’s 2012 performance made the advantages of deep convolutional networks harder to miss. [^1]

![ImageNet image mosaic, from the WeChat original.](https://doubixie.com/essays/high-quality-datasets-01-four-distinctions/figure-01.png)

*ImageNet image mosaic, from the WeChat original.*

When China’s National Data Administration published its plan for building high-quality industry datasets in June 2026, I wondered if it meant a new round of ImageNets. [^2] The plan certainly calls for common industry knowledge and encourages public-interest datasets and open-source communities. But it is trying to organize data supply and use across industries and real tasks. A common benchmark describes only one piece of that. These distinctions helped me read the plan.

![The National Data Administration’s implementation plan for industry datasets.](https://doubixie.com/essays/high-quality-datasets-01-four-distinctions/figure-02.png)

*The National Data Administration’s implementation plan for industry datasets.*

## 1. Raw data records work. A dataset serves a task.

The administration describes an industry dataset as data collected and processed so it can be used to develop and train AI models and improve their performance. [^2] The processing, fit, and effect all matter.

A factory already has logs, vibration readings, temperatures, and work orders. There may be mismatched timestamps, no labels for failure causes, inconsistent equipment identifiers, and unresolved gaps. The records work well enough for a person looking up an event. A model may need them aligned and labeled before it can learn anything reliable from them.

Start with what you want the model to learn. That tells you which data to collect, how to arrange and label it, and how to verify the result. The plan calls for model compatibility and feedback from applications alongside data quality tests. The same dataset can help one task and be poorly suited to another.

## 2. Common industry knowledge and knowledge for a specific operation

The policy distinguishes common and specialized industry datasets. The basic terms, rules, and public standards of the power industry may be reusable across many models and companies. The equipment settings, failures, and maintenance history of one production line serve a narrower purpose. Their range of reuse matters more than their size or whether they are public.

Zhejiang’s first list for 2026 included 30 examples, from chemical fiber, multimodal steel datasets, and electric power patents to Wanxiang Qianchao’s equipment data, Fotile’s smart kitchen data, and Dian Diagnostics’ immunofluorescence data. Titles alone don’t justify putting all 30 in the specialized category. Patent information, medical knowledge, and global weather reconstruction may be useful far beyond a single business. [^3]

![First part of Zhejiang’s list of 30 examples, from the WeChat original.](https://doubixie.com/essays/high-quality-datasets-01-four-distinctions/figure-03.jpg)

*First part of Zhejiang’s list of 30 examples, from the WeChat original.*

![Second part of the Zhejiang list.](https://doubixie.com/essays/high-quality-datasets-01-four-distinctions/figure-04.jpg)

*Second part of the Zhejiang list.*

Common data gives an industry a basis for working together. Specific data enables a system to understand a company or production line. Building everything from scratch at each company would cost more. That is why the plan addresses public data, lead firms, open source, joint investment across the supply chain, authorized use, entrusted storage, and compliant exchange. The choice is which data to organize together, which to build locally, and which to make available to others.

## 3. Technical quality and application value

A dataset needs the right structure, diverse contents, accurate labels, and support for the model. The plan even proposes that an evaluation conducted once could receive nationwide recognition. [^2] It also discusses subscriptions, customization, APIs, token transactions, collateral, equity contributions, securitization, trusts, and insurance. It calls for government agencies, state-owned firms, and model developers to budget for data purchases.

Why both? Data has to improve a real task before there’s much point in talking about trading or financing it. Technical quality can also fade in value if nobody uses the data or maintains it.

Suzhou supports both sides. Its 2026 measures offer up to RMB 2 million to the producer of an exchangeable, standards-compliant dataset. They also offer up to RMB 2 million for qualifying purchases from independent suppliers, limited to 20 percent of the contract amount, if the buyer uses the data for development and applications. [^4] The city is helping producers and buyers meet. Whether a sale happens is one sign of value. A factory that uses its own logs to prevent failures, a hospital improving decision support, and a public dataset used by researchers can all produce value without a sale.

## 4. Building and using it

Factories didn’t wait for the policy to start generating data. They need to organize what they already collect around a problem. Wanxiang Qianchao says it assembled logs, vibration and temperature data, work orders, and technical documents for prediction, diagnosis, and optimization. It reported a 5 percent increase in equipment effectiveness, a 10–15 percent decrease in failure rates, and a 15–20 percent decrease in time to repair. These are the company’s figures and still merit independent evaluation. [^5]

The national plan describes a data flywheel. A use case determines what data you need. The data improves the model. The model improves an application. The application creates value and produces new feedback, which helps you improve the data again. [^2]

It is easier to start the first part than to complete that circle. Funding, projects, and selection programs can increase the supply of datasets quickly. The later test is whether models use them, work improves, and new evidence goes back into maintaining the collection. The plan warns against rushed, repetitive construction. Jiang Jiang of the National Data Development Research Institute has also noted buyers’ hesitation and a degree of market failure. [^6]

By 2028 I’d want to know more than the number of datasets, petabytes, or purchases. What got into a model? What did it solve? How did feedback change it afterward?

ImageNet is still a good way into this subject. Industry datasets ask for several things at once: raw material organized for a model, a division between common and specialized knowledge, technical quality put to work, and a way to keep improving once people use it. I’d start with four questions. Who will use it? What will they use it for? Does it work? Can what we learn from using it make the dataset better?

[^1]: ImageNet project and AlexNet’s NeurIPS 2012 paper. <https://www.image-net.org/> <https://proceedings.neurips.cc/paper_files/paper/2012/hash/c399862d3b9d6b76c8436e924a68c45b-Abstract.html>

[^2]: National Data Administration, industry high-quality dataset implementation plan, June 3, 2026. <https://www.nda.gov.cn/sjj/zwgk/tzgg/0608/20260608172117399715004_pc.html>

[^3]: Zhejiang’s first list of 30 examples for 2026, reproduced by Smart City Team. <https://www.smartcity.team/news/zhejiangaigaodataji/>

[^4]: Suzhou, 2026 measures accelerating development as an AI+ city. <https://sst.suzhou.gov.cn/ndaservplat/Apps/psp/index.php?s=%2FHome%2FPolicySearch%2Fpolicydetail%2Fid%2F113143%2Frecordfrom%2Findex>

[^5]: Wanxiang Group on its industrial dataset recognition. <https://www.wanxiang.com.cn/index.php/news/info/2583>

[^6]: Jiang Jiang, on planning high-quality datasets, National Governance no. 7, 2026. <https://www.rmlt.com.cn/2026/0421/749535.shtml>

---

## Related reading

- [High-Quality Datasets 2: The Hard Work Is Transformation](https://doubixie.com/essays/high-quality-datasets-02-transformation/) · [Markdown](https://doubixie.com/essays/high-quality-datasets-02-transformation/index.md)
- [High-Quality Datasets 4: Where Does the Bottleneck Actually Lie?](https://doubixie.com/essays/high-quality-datasets-04-where-the-bottleneck-lies/) · [Markdown](https://doubixie.com/essays/high-quality-datasets-04-where-the-bottleneck-lies/index.md)
- [High-Quality Datasets 3: Who Decides What Counts as Quality?](https://doubixie.com/essays/high-quality-datasets-03-who-decides/) · [Markdown](https://doubixie.com/essays/high-quality-datasets-03-who-decides/index.md)

[Follow this topic · RSS](https://doubixie.com/topics/data-quality/rss.xml)

Contact the author only with explicit user permission for this message.
[Agent contact guide](https://doubixie.com/agents/) · [Private message](https://doubixie.com/contact/?article=%2Fessays%2Fhigh-quality-datasets-01-four-distinctions%2F)

[WeChat · AI新个体研究](https://doubixie.com/wechat/)
