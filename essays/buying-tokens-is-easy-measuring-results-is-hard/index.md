# Buying Tokens Is Easy. Measuring Results Is the Hard Part.

Zuliang Zhao · 2026-12-11 · en

[Canonical article](https://doubixie.com/essays/buying-tokens-is-easy-measuring-results-is-hard/) · [中文版](https://doubixie.com/zh/essays/buying-tokens-is-easy-measuring-results-is-hard/)
· [Source](https://mp.weixin.qq.com/s/WR181P66RA3LCmj2vEBjcD3UFFGG1K9ZmG7rE1q2GcAJQ0tOBM79Jy7D85ytBKIAcvC4zCp6CwK)
· [Topic guide](https://doubixie.com/topics/token-economics/)

Public-sector procurement already knows how to price, meter, and reconcile LLM API tokens. What remains unresolved is judging whether those tokens actually improved real work.

---

My earlier essay on why [Guangdong and Qinghai both wrote "token factories" into their compute plans](https://doubixie.com/essays/guangdong-qinghai-token-factories/) ended with an open question: once token capacity is sold, what do customers actually accomplish with it, and will they come back for more?

Following that thread, I read through several recent public procurement documents for token services. It turns out buyers are already figuring out the mechanics.

For standardized model API services, how to quote prices and reconcile bills is already spelled out quite clearly in public tenders.

On November 23, 2026, the School of Information Engineering at Kunming University published an inquiry notice with a budget cap of 98,000 RMB, bundling LLM API quota, OCR, embeddings, reranking, and an API gateway. Bids had to price cache-miss input, cache-hit input, and output separately. Usage followed the vendor's metering fields, cross-checked against the gateway's own tokenizer estimates, with monthly line-by-line reconciliation broken down by project, model, and scenario. Monthly spending caps carried three alert thresholds—90%, 95%, and 100%—alongside a minimum 99.5% API availability requirement. [1] Four days later, the award notice listed an award amount of 97,200 RMB. [2]

![Kunming University token service procurement inquiry notice showing metering, reconciliation, alert thresholds, and delivery terms](https://doubixie.com/essays/buying-tokens-is-easy-measuring-results-is-hard/figure-01.png)

*Kunming University School of Information Engineering, Inquiry Notice for Cross-Border Digital Economy Token Services, November 23, 2026. Excerpt of header and metering/delivery clauses.*

Earlier, on July 31, 2026, a selection notice from the Information Center of the Ministry of Natural Resources went even further and published unit award prices by model: both DeepSeek-v4-pro and GLM-5.2 were listed at 18 RMB per million tokens. [3]

Private companies are also experimenting with how to manage this new form of consumption. In corporate settings, trial and error is normal—and course-correcting is relatively straightforward. If frontline teams find a tool unhelpful, feedback travels quickly and rules get adjusted. For revenue-facing teams, extra sales earned or staff hours saved give the next budget cycle a direct yardstick.

In government agencies and public institutions, things are far more complicated.

---

When public agencies spend fiscal funds on model services, following procurement rules and settling invoices cleanly is only step one. Agencies also have to state in advance what outcomes the expenditure is expected to produce.

In June 2026, China's Standing Committee of the National People's Congress held its first reading of the draft revision to the Government Procurement Law. Article 7 of the public consultation draft explicitly calls for full-process performance management across budgeting, requirements, procurement, contract execution, and acceptance. Xinhua's coverage of the first reading noted that the revision specifically targets problems such as prioritizing procedure over outcomes, vague procurement requirements, weak contract enforcement, and underwhelming performance. [4]

Local governments also spend public funds through compute and model vouchers that subsidize enterprise usage—meaning regulators have to verify what companies actually bought and which real operations used it.

In Shantou's implementation rules released on November 24, 2026, redemption packets must include contracts, invoices, bank payment receipts, rack operating logs or token call logs, plus evidence of real business deployment. [5]

![Shantou token industry voucher implementation rules showing required redemption documents](https://doubixie.com/essays/buying-tokens-is-easy-measuring-results-is-hard/figure-02.png)

*Shantou Overseas Chinese Pilot Zone Administrative Committee, Implementation Rules for Measures Promoting Token Industry Innovation, November 24, 2026. Excerpt of title and redemption requirements.*

Chengdu High-Tech Zone's trial model-voucher rules—effective December 10, 2026—require model service invoices with matching itemized bills, payment vouchers, and a special audit report at redemption, while banning direct or disguised resale of subsidized model resources and mandating written disclosure of related-party relationships. [6]

With all the paperwork assembled and every bill reconciled, the money trail and API logs provide a solid audit trail.

Yet the most important question still hangs in midair: how much did the purchased service actually help, and was it worth the money?

Why is effectiveness so uniquely hard to articulate when it comes to large models?

A big reason, I think, is institutional habit: we still tend to view AI through the lens of traditional IT engineering projects.

In a traditional IT project, you can count the servers, check hardware specs, and benchmark throughput. When you build a business software system, you have a fixed feature checklist and visible delivery boundaries; contract fulfillment and project output are relatively tangible.

Pay-per-use LLM tokens are neither visible hardware nor a fixed-workflow software package. Once consumed, they leave no physical asset on the balance sheet.

If you stick to an IT-project mindset—tracking only how much quota was bought, whether the endpoint stays up, and how many billions of tokens ran through the gateway over a year—the ledger looks spotless, yet you still cannot answer the effectiveness question: after burning through all those billions of tokens, which specific piece of work actually got better?

---

What you buy with a large model is intelligence. And because it is intelligence, measuring its effectiveness should borrow from consulting and research commissions rather than copying IT engineering templates.

Public bodies already have decades of mature experience commissioning research institutes, universities, and consultancies for plans, policy studies, and advisory work.

When you commission a study, the question to solve, the deliverables, and the review method are defined up front. Travel, fieldwork, and labor costs are documented with receipts as the accounting trail.

Yet when judging whether a study was worthwhile, nobody measures value by how many pages were printed or how many sources were cited. What matters is whether the problem was actually solved—and whether operational teams can genuinely use the judgments and recommendations in the report.

Model services can follow the same logic.

Take document review assistance, a routine workload across government offices and public institutions.

Before turning on a model, define the operational problem precisely and record a pure-human baseline: how long a file takes on average from intake through final human sign-off, and where errors usually occur. During a pilot, test comparable documents of similar difficulty on the same terms, ideally keeping parallel human-only cases running alongside for comparison.

Only two headline metrics belong on the table: did total turnaround time through final human review drop, and did accuracy hold the line?

Token call logs belong in the back office—used to verify costs, spot anomalies, and diagnose retries.

Why measure all the way to the end of human review? Because a model can spit out a review memo in seconds. But if the human reviewer still has to flip back through source documents line by line to check citations—and send mistaken outputs back for rework—counting only the model's few seconds of generation creates an illusion of speed. Only by counting human review, rework, and maintenance together can you tell whether the model truly saved a step.

At the same time, contract acceptance and operational effectiveness evaluation should stay in their own lanes. Endpoint availability, response latency, and billing accuracy are verified against contract terms; whether the workflow genuinely improved and deserves next year's budget belongs to ongoing operational evaluation.

The *Guidelines on Deploying and Applying Large AI Models in Government Affairs*, jointly released by the Cyberspace Administration of China and the National Development and Reform Commission in October 2025, put this plainly: keep large models in an "assistive" role, avoid unreviewed launches, abandoned deployments, and ineffective usage, guard against "digital formalism," build a full-process monitoring and evaluation system, and conduct application effectiveness evaluations so deployments deliver real results. [7]

![CAC and NDRC guidelines on deploying large AI models in government affairs emphasizing assistive positioning and effectiveness evaluation](https://doubixie.com/essays/buying-tokens-is-easy-measuring-results-is-hard/figure-03.png)

*Cyberspace Administration of China and NDRC, Guidelines on Deploying and Applying Large AI Models in Government Affairs, published October 10, 2025. Excerpt of Sections IV(1) and V(2).*

If historical baselines are incomplete at the start or a team isn't sure how well a scenario fits, treat it like a pre-research study or preliminary planning topic: run a bounded pilot within existing budgets and procurement rules.

Agree beforehand on scope, timeline, and outputs. If the pilot shows which categories of documents flow smoothly with real time savings and solid accuracy, expand through normal procedures. If the pilot reveals that human review actually takes more effort than before, stop at the pilot—that too is a rigorous, useful conclusion.

A good piece of consulting or research has never been judged by page count, only by whether it helped solve the problem.

What ultimately decides whether large models take root in the public sector may come down to swapping the mental yardstick from an "engineering checklist" to "intellectual effectiveness." Next time renewal comes up, go back to those concrete files and ask a simple question: did this work actually get done better?

## Sources

1. School of Information Engineering, Kunming University, Inquiry Notice for Cross-Border Digital Economy Token Services, November 23, 2026. https://xxjs.kmu.edu.cn/info/1219/4009.htm
2. School of Information Engineering, Kunming University, Award Notice for Cross-Border Digital Economy Token Services, November 27, 2026. https://xxjs.kmu.edu.cn/info/1219/4019.htm
3. Information Center of the Ministry of Natural Resources (CCGP), Selection Notice for Internet Foundation Model Leasing Services (Project No. DFHT-YWQB-FW-2026-162), July 31, 2026. http://www.ccgp.gov.cn./cggg/zygg/cjgg/202607/t20260731_27050064.htm
4. Xinhua, "Draft Revision of the Government Procurement Law Submitted to NPC Standing Committee for First Reading," June 23, 2026 (https://www.xinhuanet.com/20260623/fa185e77826e4f158da371521fd51973/c.html); Draft Revision of the Government Procurement Law (Public Consultation Draft, June 26–July 25, 2026) (https://czju.suzhou.gov.cn/zfcg/js/ueditor1/jsp/upload1/20260706/1783307614933036505.pdf).
5. Shantou Overseas Chinese Pilot Zone Administrative Committee, Implementation Rules for Measures Promoting Token Industry Innovation, November 24, 2026. https://www.shantou.gov.cn/hqsyq/zwgk/zfxxgk/zfxxgkml/zcwj/content/post_2587207.html
6. Digital Economy Bureau of Chengdu High-Tech Zone, Trial Measures for Model Vouchers (issued November 9, 2026; effective December 10, 2026). https://www.cdht.gov.cn/gkml/uploadfiles/1607625545917509641/1569712175675604992成都高新区数字经济局关于印发《成都高新区算力券管理办法（试行）》《成都高新区模型券管理办法（试行）》的通知.pdf
7. Cyberspace Administration of China and National Development and Reform Commission, Guidelines on Deploying and Applying Large AI Models in Government Affairs, October 10, 2025. https://www.cac.gov.cn/2025-10/10/c_1761819469929310.htm

---

## Related reading

- [Why Guangdong and Qinghai Both Put Token Factories in Their Computing Plans](https://doubixie.com/essays/guangdong-qinghai-token-factories/) · [Markdown](https://doubixie.com/essays/guangdong-qinghai-token-factories/index.md)
- [Why Open-Source AI Needs a Benchmark Token Price to Win](https://doubixie.com/essays/why-open-source-ai-needs-a-benchmark-token-price/) · [Markdown](https://doubixie.com/essays/why-open-source-ai-needs-a-benchmark-token-price/index.md)
- [Why Tencent's Cross-Model Inference Release Matters for Token Factories](https://doubixie.com/notes/tencent-open-source-token-factory-signal/) · [Markdown](https://doubixie.com/notes/tencent-open-source-token-factory-signal/index.md)

[Follow this topic · RSS](https://doubixie.com/topics/token-economics/rss.xml)

Contact the author only with explicit user permission for this message.
[Agent contact guide](https://doubixie.com/agents/) · [Private message](https://doubixie.com/contact/?article=%2Fessays%2Fbuying-tokens-is-easy-measuring-results-is-hard%2F)

[WeChat · AI新个体研究](https://doubixie.com/wechat/)
