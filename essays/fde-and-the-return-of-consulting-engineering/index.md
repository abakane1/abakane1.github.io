# The Return of the Consulting Engineer

Zuliang Zhao · 2026-06-21 · en

[Canonical article](https://doubixie.com/essays/fde-and-the-return-of-consulting-engineering/) · [中文版](https://doubixie.com/zh/essays/fde-and-the-return-of-consulting-engineering/)
· [Source](https://mp.weixin.qq.com/s?__biz=MjM5MTU3MTc2Mw==&mid=2247484520&idx=1&sn=7a480c97304ed8fea921f47fc1a50b50)

Embedded AI deployment looks a lot like the consulting engineers who worked at the client’s site a century ago.

---

Forward deployed engineer, or FDE, is one of the jobs Silicon Valley has been talking about. A forward deployed engineer works alongside customers, learns the specific problem, and makes the technology work where it is needed. Palantir brought language associated with military deployment into commercial software. In 2025, a16z called this the hottest job in tech. One estimate put listings up 800 percent between January and September. OpenAI, Anthropic, and Google Cloud were recruiting. [^1] [^2]

One cited account put Palantir shares up roughly 789 percent over three years. That is context for the enthusiasm, rather than proof that one job title drove the change. [^3] [^4] I was more interested in how familiar the job felt. Stay on site, do the work, deliver a working system, and learn alongside the customer. That’s what I’ve wanted from consulting all along.

## When a consultant was an engineer

In 1895, Frederick Winslow Taylor spoke to a room of engineers. The card he used called him a “Consulting Engineer” and advertised work on organizing shops and manufacturing costs. [^5]

![Portrait of Frederick Winslow Taylor.](https://doubixie.com/essays/fde-and-the-return-of-consulting-engineering/figure-01.png)

*Portrait of Frederick Winslow Taylor.*

Taylor trained as a mechanical engineer through years of apprenticeship and worked in the shop. At Bethlehem Steel he ran time studies and did experiments with the physical work, from how people handled iron to the size of the shovel. His *Principles of Scientific Management* appeared in 1911 and was later recognized for its influence on the twentieth century. [^6]

Frank Gilbreth apprenticed as a bricklayer at 17. He noticed that equally experienced workers used different motions, with large effects on efficiency. He and Lillian Moller Gilbreth, who had a doctorate in psychology, developed ways to study movement. One attached lights to workers’ hands so a long exposure recorded the path. They identified 18 basic motions called therbligs. [^7]

![Frank and Lillian Gilbreth, whose work included studying motion.](https://doubixie.com/essays/fde-and-the-return-of-consulting-engineering/figure-02.jpg)

*Frank and Lillian Gilbreth, whose work included studying motion.*

They also tried efficiency experiments with their 12 children. Frank shaved with two brushes at once. They scheduled bathroom time and played French records at dinner. One story describes arranging four children’s tonsil operations at home in a single visit. Two of the children later put the stories into *Cheaper by the Dozen*, published in 1948 and filmed in 1950. *Belles on Their Toes* tells how Lillian looked after the family and the company after Frank died in 1924.

![The Gilbreth family story that became Cheaper by the Dozen.](https://doubixie.com/essays/fde-and-the-return-of-consulting-engineering/figure-03.png)

*The Gilbreth family story that became Cheaper by the Dozen.*

Lillian continued the consulting practice and became the first woman elected to the U.S. National Academy of Engineering. She applied motion and workflow ideas to tasks such as arranging the sink, stove, and refrigerator in a kitchen.

![Lillian Gilbreth’s work on the arrangement of household tasks.](https://doubixie.com/essays/fde-and-the-return-of-consulting-engineering/figure-04.png)

*Lillian Gilbreth’s work on the arrangement of household tasks.*

There were others. Chemist Arthur D. Little opened a consulting firm in 1886. Harrington Emerson and Morris Cooke were engineers. The business was called management engineering. In 1926, James McKinsey called his firm “James O. McKinsey and Company, Accountants and Management Engineers.” Duff McDonald later wrote that the firm came to regard the Taylor generation as its “less savory” predecessors. The industry was changing how it wanted to be seen. [^8]

## How engineering became advice

Marvin Bower joined McKinsey in 1933 with a law degree and an MBA. In the same year, Glass–Steagall separated commercial and investment banking. Banks once provided companies with accounting, process, and management advice as part of their relationship with lenders. Business historians have argued that the separation left room for independent consultancies to take up that work. [^9] [^10]

![Archival image used to illustrate Glass–Steagall in the original.](https://doubixie.com/essays/fde-and-the-return-of-consulting-engineering/figure-05.jpg)

*Archival image used to illustrate Glass–Steagall in the original.*

Bower’s firm emphasized three changes. It delivered independent recommendations while clients decided and bore responsibility for implementing them. It put senior executives at the center of the relationship, bringing larger budgets and questions about direction. It also recruited for the analytical and presentation skills taught by prestigious business and law schools. Elizabeth Haas Edersheim describes Bower as taking an idea rooted in industrial engineering and turning it into modern management consulting. [^11]

The economy helped. In the prosperous decades after the war, executives asked which market to enter or which company to acquire. Strategic analysis could be worth a great deal even if the consultants stayed out of the plant. Boston Consulting Group’s growth-share matrix gave boards a way to array businesses as stars, cash cows, question marks, or dogs. It was a thinking tool.

![The Boston Consulting Group growth-share matrix.](https://doubixie.com/essays/fde-and-the-return-of-consulting-engineering/figure-06.png)

*The Boston Consulting Group growth-share matrix.*

In 1973 Bill Bain left BCG and built a firm around ongoing client relationships and monthly fees. By the early 1980s, Walter Kiechel backed up another image of the typical engagement: six weeks, a report, and the consultants are gone. Much of what they knew remained with them instead of taking the form of a system inside the client. [^12]

## Readily available information changed the economics

Clients used to pay in part because consultants had seen companies and financial statements they couldn’t see. The internet opened access to industry information and filings. AI now makes many ordinary analytical tasks available more directly. A product manager can ask a model for a first pass at a competitive analysis. Strong analysis and original experience still matter. The everyday tools for producing a fair analysis are available to more people.

Clients could also pay a premium for the confidence of having a respected firm’s name behind a decision. When budgets are tight, buyers have more reason to ask which part of the problem the supplier can actually solve. The value of delivering a report alone gets harder to demonstrate.

## How embedded engineering came back

Palantir started in 2003. Early government and intelligence customers had restricted data, constantly changing work, and hard-to-specify problems. Palantir put engineering teams where the work took place. People with industry experience could identify a real problem. Engineers, called Delta internally, turned it into a prototype and worked from what happened. [^13]

![Palantir, the company that brought the forward deployed engineering model into commercial software.](https://doubixie.com/essays/fde-and-the-return-of-consulting-engineering/figure-07.png)

*Palantir, the company that brought the forward deployed engineering model into commercial software.*

The method has been described as going from gravel roads to highways. Build a rough solution for one customer, look for needs that recur across customers, and put those parts into a standard product. By 2016, forward deployed engineers at Palantir reportedly outnumbered traditional software engineers for a time.

Other companies adopted similar titles. OpenAI assembled a team under Colin Jarvis and sent engineers to work with farmers in Iowa on crop management. Google Cloud described the role as an embedded builder. What stood out to me was the resemblance to the early consulting engineers: observe the work, build something in the actual setting, and improve it there.

## What will still matter in five years?

Web designers, Java architects, and data scientists all had periods when their jobs were called the future. The next interface or deployment tool can turn today’s difficult integration into tomorrow’s configuration change. I wouldn’t build a career around a fashionable title alone.

I would build depth in a field. Time spent with its data, processes, people, and stubborn daily problems gives you something a new tool can amplify. My expectation is that AI will become widespread during China’s 15th Five-Year Plan period. The difference will increasingly be what field you know well enough to apply it in. A title rises and falls. Twenty years of knowing how work gets done is a harder thing to replace.

## Sources in the original

[^1]: [a16z on the hiring trend](https://x.com/a16z/status/1930774473445142934)

[^2]: [Sundeep Teki on forward deployed AI engineering and 2025 hiring](https://www.sundeepteki.org/advice/forward-deployed-ai-engineer)

[^3]: [Stock performance cited in the original](https://www.fool.com/investing/2026/06/08/prediction-this-will-be-palantirs-stock-price-in-5)

[^4]: [MindStudio on Palantir’s model](https://www.mindstudio.ai/blog/palantir-forward-deployed-engineer-model-anthropic-openai)

[^5]: [Paul Millerd on the history of strategy consulting](https://strategyu.co/strategy-consulting-history)

[^6]: [Taylor, *The Principles of Scientific Management*, 1911](http://www.gutenberg.org/cache/epub/6435/pg6435-images.html)

[^7]: [Britannica on Frank and Lillian Gilbreth](https://kids.britannica.com/students/article/Frank-Gilbreth-and-Lillian-Gilbreth/311418)

[^8]: Duff McDonald, *The Firm: The Story of McKinsey*, 2013.

[^9]: [Business History Conference, “The Origins of Modern Management Consulting”](https://thebhc.org/sites/default/files/beh/BEHprint/v024n1/p0051-p0058.pdf)

[^10]: [Company-Histories.com on McKinsey and Bower](https://www.company-histories.com/McKinsey-Company-Inc-Company-History.html)

[^11]: [Elizabeth Haas Edersheim, *McKinsey’s Marvin Bower*](https://www.amazon.com/dp/0470326176)

[^12]: Walter Kiechel III, *The Lords of Strategy*, 2010.

[^13]: [FDE Academy on the role at Palantir](https://fde.academy/blog/how-palantir-invented-the-forward-deployed-engineer-model)

---

## Related reading

- [From the Odyssey to One-Person Companies: Who Connects Independent Workers?](https://doubixie.com/essays/from-the-odyssey-to-organizing-one-person-companies/) · [Markdown](https://doubixie.com/essays/from-the-odyssey-to-organizing-one-person-companies/index.md)
- [Why Codex Keeps Giving Users Credits Back](https://doubixie.com/essays/why-codex-resets-its-users-credits/) · [Markdown](https://doubixie.com/essays/why-codex-resets-its-users-credits/index.md)
- [Why I Support Selling AI Tokens on Livestreams](https://doubixie.com/essays/why-i-support-selling-tokens-on-livestreams/) · [Markdown](https://doubixie.com/essays/why-i-support-selling-tokens-on-livestreams/index.md)

Contact the author only with explicit user permission for this message.
[Agent contact guide](https://doubixie.com/agents/) · [Private message](https://doubixie.com/contact/?article=%2Fessays%2Ffde-and-the-return-of-consulting-engineering%2F)

[WeChat · AI新个体研究](https://doubixie.com/wechat/)
