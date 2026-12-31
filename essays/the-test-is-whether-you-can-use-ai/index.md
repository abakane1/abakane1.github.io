# The Real Test Is Whether You Can Use AI

Zuliang Zhao · 2026-07-17 · en

[Canonical article](https://doubixie.com/essays/the-test-is-whether-you-can-use-ai/) · [中文版](https://doubixie.com/zh/essays/the-test-is-whether-you-can-use-ai/)
· [Source](https://mp.weixin.qq.com/s?__biz=MjM5MTU3MTc2Mw==&mid=2247484949&idx=1&sn=589c70b5926ba090f9a51b5f2b33ffd7)

A public-sector security example shows why knowing the work can matter more than waiting for a better model.

---

On a research trip in Guangdong, I saw a public-sector AI security setup that stuck with me. It put one firewall before the model to check input and another after it to hold output for review. Behind the simple outline was a complex set of rules about what could pass and who had to check it.

My first thought was that it looked old-fashioned. Today AI security conversations are full of model alignment, behavioral constraints, and end-to-end monitoring. Five minutes later I could see why this particular design made sense. It reminded me of Deng Xiaoping’s remark about the cat that catches mice.

## Work has conditions the model doesn’t get to choose

AI gives people a good hammer. Some things I wouldn’t have attempted before are now within reach. It’s satisfying to try the tool and get further than you expected. The problem comes when you carry the same hammer into another setting and swing before looking.

The project I saw had three conditions. Data had to stay inside the network. The people using it weren’t technical. If something went wrong, someone had to answer for it. Explain alignment to those people and they may have one direct question: **Who signs off when something goes wrong?**

I knew the technical explanation and couldn’t answer that question. The two-firewall arrangement could. Inputs went through a filter, outputs faced a second review, and the supplier had defined responsibility for the system. You could see who signed off.

## Getting something to run is harder than it sounds

I learned to program and used to think of elegant engineering as clean abstractions and concise, coherent code. Many systems doing useful work in one field would be uncomfortable to look at under that standard. They might be a collection of fixed rules, an old macro in a spreadsheet, or a script somebody runs every evening.

Ask the person keeping it running and you might hear, “I inherited it. I can’t explain every part, but it works.” In a specialized setting that can count for more than an impressive paper. The system has to help somebody get the job done.

That’s part of why vibe coding caught on. People tried the model they had instead of waiting for a better version, cheaper inference, or a future model that could do it on its own. The code may be messy. The mouse gets caught today.

## Learn enough about the work to find a way in

A product team can always say it is waiting for the technology to mature. The work carries on in the meantime. Dig deeply enough into a particular problem and a way forward may appear. It might combine a firewall and a model, a spreadsheet macro and an API, or automated screening and human judgment.

An outsider may see an ugly arrangement. Someone responsible for the work may see that it lives and solves a problem. In those settings, “we can wait for a smarter model” can hide a simpler difficulty: we still don’t understand enough about the work to make the model useful.

Working with AI is part of how you get good at it. Whatever cat you have today, ask which mouse it can catch. By the time the perfect cat arrives, that mouse may have gone.

---

## Related reading

- [America’s Parties Have More Than Two Positions on AI](https://doubixie.com/essays/us-midterms-ai-positions/) · [Markdown](https://doubixie.com/essays/us-midterms-ai-positions/index.md)
- [Don’t Get Too Attached to Local AI Deployment](https://doubixie.com/essays/dont-get-too-attached-to-local-deployment/) · [Markdown](https://doubixie.com/essays/dont-get-too-attached-to-local-deployment/index.md)
- [High-Quality Datasets 3: Who Decides What Counts as Quality?](https://doubixie.com/essays/high-quality-datasets-03-who-decides/) · [Markdown](https://doubixie.com/essays/high-quality-datasets-03-who-decides/index.md)

Contact the author only with explicit user permission for this message.
[Agent contact guide](https://doubixie.com/agents/) · [Private message](https://doubixie.com/contact/?article=%2Fessays%2Fthe-test-is-whether-you-can-use-ai%2F)

[WeChat · AI新个体研究](https://doubixie.com/wechat/)
