# High-Quality Datasets 2: The Hard Work Is Transformation

Zuliang Zhao · 2026-07-31 · en

[Canonical article](https://doubixie.com/essays/high-quality-datasets-02-transformation/) · [中文版](https://doubixie.com/zh/essays/high-quality-datasets-02-transformation/)
· [Source](https://mp.weixin.qq.com/s/r04hm0V3mgrlv0b7wcl6RQ)
· [Topic guide](https://doubixie.com/topics/data-quality/)

Four ways a dataset can earn another year of investment, from preventing losses to enabling a new service.

---

The previous installment asked what a high-quality dataset is. Here’s the question I left at the end. Once you’ve built one, how do you get it used? Who will keep paying for it?

Cleaning, labeling, aligning, and validating data are hard. They can at least go into a project plan, a technical specification, and an acceptance checklist. None of those will tell you whether a model needs the data, a business unit wants to put it into a process, or the company will budget for it next year.

## A project can deliver a dataset. The company still has to make the numbers work.

Many high-quality datasets today begin as projects. They get a budget, an owner, a deliverable, and an acceptance test. To last, a dataset has to become a product or an input that a company continues to use. A project asks whether the work was delivered. A company asks which losses it can avoid or what it can earn.

China’s National Data Administration has warned that building datasets outside any real use case wastes resources and makes continued operation hard. [1] It has also pointed out a reason buyers hesitate: it is hard to measure the business improvement a dataset brings. [2]

Paying for data includes much more than a purchase on an exchange. A company can pay to organize its own records, pay experts to label them, train a model, integrate it into production, and keep people on the work. I see four reasons it might do that.

| Return | Existing business | New products and services |
| --- | --- | --- |
| Lose less | Detect risks before they become incidents | Turn risk assessment and sharing into a service |
| Earn more | Reduce repeated work and improve efficiency | Do work that was previously out of reach |

These are returns, not types of dataset or successive stages. A company can start with one verifiable benefit in one task.

## 1. Prevent an avoidable loss

Maintenance is a straightforward example. Wanxiang Qianchao combined equipment logs, high-frequency vibration readings, temperature measurements, work orders, and technical documents. It used the data for prediction, diagnosis, and optimization. The company reported a 5 percent improvement in overall equipment effectiveness, a 10–15 percent decrease in failures, and a 15–20 percent decrease in repair time. [3]

The model can spot a problem in information that once sat in sensors, records, and experienced workers’ heads. A dataset may repay the investment through fewer stoppages without a single external sale. A loss you used to accept after it happened becomes a risk you can see in time to act.

## 2. Make a risk possible to price

Insurance is another way to avoid losing money. Zhongbao Auto Services combines information about insurance, cars, electric vehicle batteries, traffic, weather, and healthcare. Insurers and service organizations can use it as data components, APIs, and datasets in underwriting, monitoring, and claims.

According to the National Data Administration’s case study, the system had reached more than 60 insurers and put more than 50 products into use. Users reduced data application costs by more than 20 percent and avoidable claims payouts by more than 10 percent. Battery data also supported EV battery underwriting, claims, and loss prevention. [4] The buyer gets a way to compare and price uncertainty that used to be hard to study.

## 3. Reduce repeated work

China Unicom created six kinds of datasets covering work such as network operation, customer service, combating telecom fraud, and business management. The organization built a production workflow for collecting, cleaning, labeling, testing, using, and evaluating the data. Thirty models used it for training and fine-tuning across close to 100 specific use cases. In its published case, the company said its no-code data pipeline could cut repeated development costs by 90 percent. [5]

A traditional information system puts a relatively stable process into software. Data used in an AI system also has to improve as people run the model and learn what it gets wrong. It can affect how work is judged, handled, and reviewed. A new data store next to the ERP system only matters if it gets into the work.

## 4. Build a service you couldn’t offer before

Sichuan Changhong brought together 22 types of data from manufacturing, credit information, and connected devices, amounting to more than 1,000 TB. It connected more than 12,000 suppliers and other companies and packaged tools, models, and resources for smaller firms.

Inside the smart display factory, linking orders, scheduling, quality inspection, and logistics brought the company’s reported order lead time down from 49 to 11 days and raised inventory turnover 145 percent. Outside the factory, it used business credit, transaction, and industry information to offer supply-chain risk assessment and financing. It also worked with partners to build datasets for embodied AI and develop robotics applications. [6]

The same data first helped Changhong run its own factory and then supported services across its supply chain. It packaged tools and expertise that other businesses could use. That may be a more promising product than putting a price on a folder of raw files.

## One verifiable return is enough to start

Dongguan Aohai Technology built a visual inspection model for chargers with 28 million inspection images, including two million defects, and a knowledge base of rules and examples from specialists. Its first question was whether inspection could get faster and more accurate.

Across five pilot lines, the reported annual labor saving per line was about RMB 500,000. Finding the cause of a defect took four to six hours instead of one to two days. The company later used warnings to reduce rework, complaints, and claims, and began packaging datasets, custom models, knowledge-base subscriptions, and annotation as services. [7]

The first benefit was enough to justify the investment. More uses emerged once the system was in place. Prevention and efficiency are sufficient reasons on their own. Start from a costly risk, recurring work, or a model task that current data cannot support. One of those gives you something to organize the data around.

Data cleaning, annotation, permissions, and compliance can be planned and tested. Making the dataset last requires a place in the company’s costs, risks, or revenue. Someone should be able to point to a stoppage avoided, work they no longer repeat, a risk they can price, or a service they can newly offer. Once one of those returns can be verified, the dataset has a chance to become a capability the company will keep investing in.

## Sources

1. National Data Administration, “Advancing Industry High-Quality Datasets Alongside AI+,” June 12, 2026.
2. National Data Administration, “Overcoming Three Barriers to Paying for Quality Data,” December 10, 2025.
3. Wanxiang Group, on Zhejiang’s recognition of Wanxiang Qianchao’s industrial dataset, April 7, 2026.
4. National Data Administration, case study on data infrastructure for insurance risk reduction and efficiency, February 8, 2025.
5. National Data Administration, China Unicom information and communications datasets, November 17, 2025.
6. National Data Administration, Sichuan Changhong’s trusted corporate data space, January 26, 2026.
7. National Data Administration, 2025 Data Elements × competition, industrial manufacturing casebook, Dongguan Aohai Technology.

---

## Related reading

- [High-Quality Datasets 1: Four Distinctions Worth Making](https://doubixie.com/essays/high-quality-datasets-01-four-distinctions/) · [Markdown](https://doubixie.com/essays/high-quality-datasets-01-four-distinctions/index.md)
- [High-Quality Datasets 3: Who Decides What Counts as Quality?](https://doubixie.com/essays/high-quality-datasets-03-who-decides/) · [Markdown](https://doubixie.com/essays/high-quality-datasets-03-who-decides/index.md)
- [High-Quality Datasets 4: Where Does the Bottleneck Actually Lie?](https://doubixie.com/essays/high-quality-datasets-04-where-the-bottleneck-lies/) · [Markdown](https://doubixie.com/essays/high-quality-datasets-04-where-the-bottleneck-lies/index.md)

[Follow this topic · RSS](https://doubixie.com/topics/data-quality/rss.xml)

Contact the author only with explicit user permission for this message.
[Agent contact guide](https://doubixie.com/agents/) · [Private message](https://doubixie.com/contact/?article=%2Fessays%2Fhigh-quality-datasets-02-transformation%2F)

[WeChat · AI新个体研究](https://doubixie.com/wechat/)
