# High-Quality Datasets 3: Who Decides What Counts as Quality?

Zuliang Zhao · 2026-08-20 · en

[Canonical article](https://doubixie.com/essays/high-quality-datasets-03-who-decides/) · [中文版](https://doubixie.com/zh/essays/high-quality-datasets-03-who-decides/)
· [Source](https://mp.weixin.qq.com/s?__biz=MjM5MTU3MTc2Mw==&mid=2247485310&idx=1&sn=a6c874a3c5b5b5ea336ea26ffa3c0ed1)
· [Topic guide](https://doubixie.com/topics/data-quality/)

China has several ways to assess AI datasets. The thresholds and credentials depend on who will accept the result.

---

Suppose the dataset has been cleaned, labeled, and accepted by the client. Can we call it high quality?

I expected the answer to look a lot like a project application. Find the standard, assemble the evidence, let a panel review it, and get a certificate. Instead, I found documents with nearly identical Chinese titles and separate rules behind them. What matters is who issued a certificate and whose measure they used.

## The first certificates preceded the technical documents

On August 28, 2025, the China Quality Certification Centre, or CQC, announced that it had issued China's first two AI dataset evaluation certificates. [1] At an event on the same day, the National Data Administration released a construction guide prepared under its direction. [2] On August 29, the National Technical Committee on Data Standardization issued four technical documents: a construction guide, format requirements, a classification guide, and a quality evaluation specification. [3]

A communications-industry standard had been published in July and took effect on November 1. [4] In November, the National Institute of Data Development launched a quality evaluation platform and reported trials with China Southern Power Grid, PipeChina, and XCMG. [5] CQC was already issuing certificates before the committee's technical documents came out. Its six-dimensional model, evaluation rule CQC92-843005-2025, and standard CQCPJ13006-2025 define its route. The institute's platform uses the committee specification as a baseline and adds its own metrics and tools. [6]

The national dataset management platform also supports dataset publication, credential applications, and quality testing. Those last two are separate processes. Local evaluators, trade associations, and calls for case studies add more options. A credential from one route may have little standing in another. [7]

![The national dataset management platform shows separate entries for credential applications and quality assessments](https://doubixie.com/essays/high-quality-datasets-03-who-decides/figure-01.png)

*Platform screenshot, August 13, 2026.*

## The status is on the document, not in its title

The committee's PDFs carry the identifiers TC609-5-2025-01, -03, and -04. They were issued as technical documents on August 29, 2025, and took effect that day. Some PDF properties call them national standards. To identify formal status, check the official register.

The national standards project, 20256913-T-907, was opened on December 31, 2025. The draft national specification even reverses the two Chinese characters for “test” and “assess” in the committee title. As of August 17, 2026 it had moved past consultation into review. Publication as a formal national standard was still pending. [8, 9]

The construction guides are easy to confuse too. The National Data Administration's August 28 guidance, the committee's August 29 technical document, and a China Academy of Information and Communications Technology research report all address dataset construction under similar titles. [2, 3, 10] YD/T 6486-2025 is an issued industry standard. CQC has its own evaluation route, and industry associations have opened standards projects of their own. [4, 6, 11] Read the complete title, the issuer, and the acceptance rules together.

## When three scores of 90 are required

The committee's TC609-5-2025-04 specification scores documentation, data quality, and model use separately on a 100-point scale. A dataset needs at least 90 in every category. A result of 96, 96, and 78 has an average over 90 and still fails.

![The committee's specification gives separate 90-point thresholds for documentation, quality, and model use](https://doubixie.com/essays/high-quality-datasets-03-who-decides/figure-02.png)

CQC's method uses six dimensions and more than sixty sub-indicators. Its application, testing, and review process has its own requirements. The push in 2026 for one evaluation with nationwide recognition reflects how much work remained in making results portable. [6, 12]

## Decide who needs the evidence before you build

For internal acceptance, start with the contract, the statement of work, and the effect on the team using the dataset. To be evaluated against the committee's specification, build the evidence for each of the three 90-point categories. For CQC certification, start with CQC's application and evaluation rules. To publish on the national platform, authenticate the entity, publish the dataset, and apply for the credential before arranging any evaluation under the platform's actual rules. For a case-study application, pay attention to deployment, users, measurable outcomes, and value as an example. [6, 7, 13]

You can pursue more than one route. Ask early who will accept which report. Discovering at sign-off that the buyer requires a certificate from a particular institution can make months of perfectly good work hard to use.

Next, classify the dataset. The committee's guide distinguishes general knowledge, general industry knowledge, and industry-specialized knowledge. The evaluation checks consistency with the declared category. A set of public web pages does not become specialist data when a project puts an industry name on it. Classification affects data sourcing, expert labeling, updates, and the model you use to test it. [3]

## Work backward into the build

The committee describes a six-step process: define the data requirement, plan the data, collect it, preprocess it, label it where needed, and validate it with the target model. [3]

![The committee's six-step construction model includes iteration and optional labeling](https://doubixie.com/essays/high-quality-datasets-03-who-decides/figure-03.png)

Labeling is optional and mainly supports supervised learning. Leave it out if the work has no labeling requirement. Start with what the model sees and produces in the intended setting, its baseline, and the improvement you want. Then plan sources, permitted use, size, update frequency, and what can be shared or delivered. If you need labels, plan sampling, review, and correction as part of the work. Test the result with the intended model. A disappointing result can point to poor coverage, absent hard cases, or inconsistent labeling. Go back to the right stage, revise, and test again.

## Make the evidence as you go

Classification, construction, and scoring documents are not a nationwide application procedure. A project may organize its own preparation, tests, expert review, reporting, correction, and retest. Treat that workflow as the project's process unless the authority says otherwise.

I use a simple check. Pick any day during the project and ask someone outside it to find where the data came from, how it was cleaned and labeled, and why a new version changed the model's performance. The source and permission records should answer the first question. Collection logs, rules, and sample results should answer the second. A baseline, evaluation results, failed examples, and version history should answer the third. If you have those, making a dataset card, dictionary, or application at the end is much easier.

For a new project, I'd put the contract, application notice, or platform rules on the desk first and find out which evidence will count. Then I'd decide the data category, build the workflow, and keep a record as the data changes. Three scores of 90 matter if that's the exam you're taking.

## Sources

1. China Quality Certification Centre, announcement of the first AI high-quality dataset evaluation certificates, August 28, 2025.
2. National Data Administration, release of the High-Quality Dataset Construction Guidance, August 28, 2025.
3. National Data Administration, announcement of pilot organizations validating high-quality dataset standards and technical documents, August 31, 2025.
4. National Public Service Platform for Standards Information, YD/T 6486-2025, general requirements for AI dataset quality evaluation.
5. National Institute of Data Development, release of the high-quality dataset evaluation platform, November 20, 2025.
6. China Quality Certification Centre, AI high-quality dataset evaluation program.
7. National Data Administration, launch of the national dataset management platform, April 29, 2026.
8. National Public Service Platform for Standards Information, national standards project 20256913-T-907.
9. National Data Administration, consultation on 22 draft national data standards, April 7, 2026.
10. China Academy of Information and Communications Technology, *Guide to Building High-Quality AI Datasets*, research report, August 2025.
11. National Group Standards Information Platform, notice of four approved standards projects from the China Mechatronics Technology and Application Association, March 2026.
12. National Data Administration, implementation plan for building high-quality industry datasets, June 2026.
13. National Data Administration General Office, call for high-quality dataset case studies, June 13, 2025.

---

## Related reading

- [High-Quality Datasets 4: Where Does the Bottleneck Actually Lie?](https://doubixie.com/essays/high-quality-datasets-04-where-the-bottleneck-lies/) · [Markdown](https://doubixie.com/essays/high-quality-datasets-04-where-the-bottleneck-lies/index.md)
- [High-Quality Datasets 2: The Hard Work Is Transformation](https://doubixie.com/essays/high-quality-datasets-02-transformation/) · [Markdown](https://doubixie.com/essays/high-quality-datasets-02-transformation/index.md)
- [America’s Parties Have More Than Two Positions on AI](https://doubixie.com/essays/us-midterms-ai-positions/) · [Markdown](https://doubixie.com/essays/us-midterms-ai-positions/index.md)

[Follow this topic · RSS](https://doubixie.com/topics/data-quality/rss.xml)

Contact the author only with explicit user permission for this message.
[Agent contact guide](https://doubixie.com/agents/) · [Private message](https://doubixie.com/contact/?article=%2Fessays%2Fhigh-quality-datasets-03-who-decides%2F)

[WeChat · AI新个体研究](https://doubixie.com/wechat/)
