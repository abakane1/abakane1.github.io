# The Search Engines I Use With Agents

Zuliang Zhao · 2026-07-13 · en

[Canonical article](https://doubixie.com/essays/search-engines-i-use-with-agents/) · [中文版](https://doubixie.com/zh/essays/search-engines-i-use-with-agents/)
· [Source](https://mp.weixin.qq.com/s?__biz=MjM5MTU3MTc2Mw==&mid=2247484903&idx=1&sn=9116ee6efa0696b490ff5a42f70325d9)

What worked for Chinese and international sources, and why finding a good result is different from reading the page.

---

An agent without search answers from what it learned in training and the material you give it. That can be out of date. The DeepSeek version I was using, for example, reported a May 2026 knowledge cutoff. Give an agent search and it can find a new paper, look up a policy that just came out, or check whether a number has changed. For research, I treat search as infrastructure.

## A small budget can buy better material

There are plenty of tutorials about free search. My experience has been that paying a little can make a real difference. Search rankings, search-engine optimization, and content farms affect what comes back. Feed an agent low-quality material and the finished work shows it. The prices and quotas below are what I encountered in July 2026.

**Zhipu.** I used GLM 5.2 more than the other options. The model had built-in search, although the quota ran on a different clock from model usage. Token allowances refreshed in five-hour windows with a weekly ceiling, while search had a monthly allowance. A regular heavy research workload would run through it. I favored the RMB 149 plan with a modest search API pack. A trial pack around RMB 10 could buy several hundred searches. Standard, Sogou, and Quark searches handled much of my daily work. I switched to Pro when I needed broader and deeper coverage. The plan and API use separate credentials. The [BigModel documentation](https://docs.bigmodel.cn/cn/api/introduction) gives the API details.

![Zhipu’s resource pack page](https://doubixie.com/essays/search-engines-i-use-with-agents/figure-01.png)

**Metaso.** It was especially good at Chinese search. Results arrived organized by themes, events, organizations, and source links. It was slower than Zhipu, which didn't matter much when I was checking figures or writing. I paid roughly three fen a search, with options to buy credits or a RMB 19 monthly membership giving 500 points a day. Its [search API playground](https://metaso.cn/search-api/playground) was a useful place to look.

![Metaso’s structured search results](https://doubixie.com/essays/search-engines-i-use-with-agents/figure-02.png)

**MiniMax.** Fast and cheap in my experience. I used it for quick lookups or to check a piece of news against another source.

**Kimi.** Its RMB 39 option gave me access to plugins for paid databases such as Tonghuashun and Tianyancha. AKShare and corporate-data interfaces can cover some of the same ground, but I had found them less dependable when a service limited requests. I was paying for predictable access as well as the model.

![Kimi’s connected data services](https://doubixie.com/essays/search-engines-i-use-with-agents/figure-03.png)

**Brave and Tavily.** Several agents supported Brave Search natively. The paid plan and card requirement put me off. Tavily returned structured results and a summary, which made it easier to decide what to open. Its free tier offered 1,000 credits per month at the time. Basic searches used about one or two credits, while a deeper research call could use 4 to 250. I tried both and used them according to budget.

## Searching finds an article. Reading gets the evidence.

WeChat articles can be difficult for a general search engine to find. When I already have the article link, I give it to the agent and ask for a readback. A web reader or browser can open the page and extract the text where access is available. With arXiv, a search result gives me a title and abstract. I decide whether the paper merits a closer look. If it does, I give the agent the link and have it read the PDF, translate key passages, and make an HTML version that suits the way I read.

![Example of an HTML research reading aid made from an arXiv paper](https://doubixie.com/essays/search-engines-i-use-with-agents/figure-04.png)

I think of the work in four steps: find relevant pages, choose the strongest ones, open and read them, and combine the evidence. A list of snippets only gets you through the first two. When choosing a service, check that your agent can fetch the actual pages as well as find their URLs.

Some sites restrict automated access. For research, I would rather pay for a small amount of dependable access through the tools the provider makes available and spend my time on the question I was trying to answer.

---

## Related reading

- [A Chart of How AI Is Entering the Workplace](https://doubixie.com/notes/how-ai-actually-enters-work/) · [Markdown](https://doubixie.com/notes/how-ai-actually-enters-work/index.md)
- [Are You Using Agents to Extend Yourself or Avoid Yourself?](https://doubixie.com/essays/are-agents-expanding-your-judgment/) · [Markdown](https://doubixie.com/essays/are-agents-expanding-your-judgment/index.md)
- [Protect Your Curiosity in the AI Era](https://doubixie.com/notes/protect-your-curiosity-in-the-ai-era/) · [Markdown](https://doubixie.com/notes/protect-your-curiosity-in-the-ai-era/index.md)

Contact the author only with explicit user permission for this message.
[Agent contact guide](https://doubixie.com/agents/) · [Private message](https://doubixie.com/contact/?article=%2Fessays%2Fsearch-engines-i-use-with-agents%2F)

[WeChat · AI新个体研究](https://doubixie.com/wechat/)
