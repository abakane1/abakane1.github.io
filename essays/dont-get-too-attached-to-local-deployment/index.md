# Don’t Get Too Attached to Local AI Deployment

Zuliang Zhao · 2026-09-04 · en

[Canonical article](https://doubixie.com/essays/dont-get-too-attached-to-local-deployment/) · [中文版](https://doubixie.com/zh/essays/dont-get-too-attached-to-local-deployment/)
· [Source](https://mp.weixin.qq.com/s?__biz=MjM5MTU3MTc2Mw==&mid=2247485436&idx=1&sn=83ad388d21cfc1f3e8785a8e7fbf047d)

Local control matters for some jobs. Which part of the system needs to stay local depends on what you want to protect and how you work.

---

Several people have asked me recently what it costs to deploy AI locally and how many resources they need. I've had versions of that conversation with at least ten groups over the past year. Most start by pricing equipment.

We've bought accelerator cards and deployed models. The machines are still running. We went from getting the models to run to using them in actual work. That experience made me value local deployment in the places it fits, and made me more skeptical of starting every project there.

## We learned to buy systems that way

For twenty years we'd buy servers, fit out a machine room, install software, and sign off on delivery. We did it with ERP, office systems, and databases. It's natural to start an AI project by buying cards. But we used to buy relatively fixed software to install on our own machines and use for five or six years. AI capability changes month by month, with different models and prices. Often the first thing to do is connect to it and see what it's useful for.

Figures reported in China put daily token usage at about 140 trillion in March 2026 and more than 500 trillion by June. On those published figures, the later number is over 3.5 times the earlier one.[^1] The industry ministry has proposed exploring compute banks and exchanges, with flexible payments by card-hour, core-hour, or tokens. The Henan Airport Area computing center offers a token API so smaller companies can access domestic capacity without a big upfront purchase.[^2] More people are plugging in and using AI. Many institutions still start by thinking they need a generator of their own.

## Let demand show up before buying the equipment

A monthly allowance for model use lets employees start work without waiting for a facility. It also shows who uses it, for which tasks, and when the peaks are. Those are good facts to have before deciding whether to build.

*Science and Technology Daily* reported on a thousand-card computing center in a western city. Less than 50% of its equipment positions were filled. Actual utilization of installed servers was below 30%. Annual operating costs exceeded RMB 30 million. The report cited an Inspur research estimate of around 30% utilization for intelligent computing centers in China. At Nanjing's computing center, average use reached 80% and peaks approached 100% after it offered computing vouchers that made trials easier for companies.[^3]

Demand for good computing can be tight while equipment elsewhere sits idle. Where you installed compute and where the work needs it can differ. Buying cards before you know the jobs, volumes, and peaks can tie up several years of spending in hardware. And the purchase is the first payment. Power, space, maintenance, security work, and adapting to new models go on after delivery.

## The model is only part of the product

People experience whether an answer is useful, whether the conversation stays in context, whether a tool call works, and whether they can revise the output. Commercial services improve those details all the time. A local stack often starts with an open model and a general interface. The organization has to keep up with everything that makes them work together.

A July case study tracked one developer over two 28-day periods with a cloud coding agent and a local model. Caching lowered the cloud API's effective unit cost below the local shared resource, and the local setup took more work to fix defects. At high utilization across several people, the local setup could cost 40.1% less overall. A local resource dedicated to one user cost 43.8% more than the cached API.[^4] It was a nonrandomized study of one developer. It shows why sharing, utilization, and the quality of the work matter to the calculation.

If staff are using faster and more helpful tools at home, expecting them to switch to a worse tool in the office is asking a lot. Low adoption can be an issue with the product. Keeping an on-premises experience competitive means maintaining a product as models, prompts, tools, and context management change. It takes a sustained engineering team.

## Choose what needs to stay inside

Keeping sensitive data inside is a real requirement. Local deployment can address some problems. Unknown web tools, phishing, weak passwords, lost devices, and poor permissions can still create risk. I wrote separately about [the difference between being safe and feeling in control](https://mp.weixin.qq.com/s?__biz=MjM5MTU3MTc2Mw==&mid=2247485315&idx=1&sn=29619b4b63aec7a59a6bc8fd7bc6306c&scene=21#wechat_redirect). A small set of sensitive jobs can deserve a local system without forcing the same setup on everyone else.

I think of three rough groups for planning. About 10% are advanced technical users who can find tools and set them up themselves. Around 80% are everyday users who need enough tokens, a useful agent platform, and tools that get real jobs done. The last 10% are handling material sensitive enough to look seriously at local inference. Those are working proportions for thinking about resources, without claiming a measured distribution.

| Where you are | What to try first | First spending priority |
| --- | --- | --- |
| No one has started | Give staff three months to try it | Reimburse token use |
| Some people use it daily and jobs are emerging | Connect a general-purpose agent | Tokens and tools |
| You have cards sitting idle | Hold off on more cards and find uses | Platforms and services |
| You have highly sensitive data | Start with local inference for the affected jobs | Suitable model and hardware |
| API bills keep outgrowing the cost of owning and operating capacity | Assess a local build in detail | Work out the full cost |

For a substantial build, I would want to see sustained API costs above the full cost of hardware and upkeep, people who will maintain it, and a real need to keep the data inside. Next time someone asks how much it costs to deploy, I'd ask to see last month's token bill. It will tell you who uses it, what they're trying to do, and how much demand changes. If the bill is blank, it's too early to know what system to buy.

[^1]: CCTV, report on Chinese computing capacity moving from product validation to volume delivery, August 27, 2026.
[^2]: Ministry of Industry and Information Technology, report on compute banks and exchanges, April 15, 2026.
[^3]: *Science and Technology Daily*, report on underused intelligent computing capacity, July 17, 2025. The site's figures came from an unnamed industry source. Inspur's 30% estimate is separate from official national statistics.
[^4]: Sheng-Wei Peng, Yi-Hsun Lin, and Yi-Pei Lee, *Inference Economics of Enterprise Coding Agents: A Case Study of Cloud vs. On-Premise LLMs*, July 2026 preprint.

---

## Related reading

- [How Wide Is the Compute Gap in the US–China AI Kitchen?](https://doubixie.com/notes/us-china-ai-compute-kitchen-firepower/) · [Markdown](https://doubixie.com/notes/us-china-ai-compute-kitchen-firepower/index.md)
- [AI Keyboards Accidentally Closed an Old Snooping Loophole](https://doubixie.com/notes/keyboard-ai-changes-a-privacy-loophole/) · [Markdown](https://doubixie.com/notes/keyboard-ai-changes-a-privacy-loophole/index.md)
- [The Real Test Is Whether You Can Use AI](https://doubixie.com/essays/the-test-is-whether-you-can-use-ai/) · [Markdown](https://doubixie.com/essays/the-test-is-whether-you-can-use-ai/index.md)

Contact the author only with explicit user permission for this message.
[Agent contact guide](https://doubixie.com/agents/) · [Private message](https://doubixie.com/contact/?article=%2Fessays%2Fdont-get-too-attached-to-local-deployment%2F)

[WeChat · AI新个体研究](https://doubixie.com/wechat/)
