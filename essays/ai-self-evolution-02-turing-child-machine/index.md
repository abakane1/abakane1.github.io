# AI Self-Evolution 2: Why Turing Wanted to Build a Child Machine

Zuliang Zhao · 2026-08-31 · en

[Canonical article](https://doubixie.com/essays/ai-self-evolution-02-turing-child-machine/) · [中文版](https://doubixie.com/zh/essays/ai-self-evolution-02-turing-child-machine/)
· [Source](https://mp.weixin.qq.com/s/gvxBGn9JGfN1FrAt3tkPfQ)
· [Topic guide](https://doubixie.com/topics/ai-self-evolution/)

Turing had a blueprint for machines that learn from experience. Making it work took advances in algorithms, data, and compute.

---

I had some time on Saturday afternoon to pick up the reading again. I stopped when I reached Alan Turing's “child machine.” He meant a machine that begins with something like a child's mind and can acquire abilities through education.

Reading Turing's 1950 paper, with an AI to help me work through it, made me realize how many of the basic questions he put in one place. What structure do you start with? How do you give a machine experience? How can rewards and punishments change its behavior? Why aren't those signals enough?

It also left me wondering why it took more than seventy years to get from that blueprint to the systems I use today.

Before Turing, there was W. Ross Ashby's Homeostat. Disturb it and the machine changes its internal state until it settles again. It already changes itself, within a design whose aim is to return it to a stable range. I think of that as the floor. Turing wanted to know how education and experience could raise the ceiling.

![W. Ross Ashby's four-unit Homeostat, built in 1948](https://doubixie.com/essays/ai-self-evolution-02-turing-child-machine/figure-01.jpg)

*Photo by [Mick Ashby](https://commons.wikimedia.org/wiki/File:W._Ross_Ashby%27s_1948_Homeostat.jpg), CC BY-SA 4.0.*

## What did Turing want to build?

![Portrait of Alan Turing in 1951](https://doubixie.com/essays/ai-self-evolution-02-turing-child-machine/figure-02.jpg)

*Photo by [Elliott & Fry](https://commons.wikimedia.org/wiki/File:Alan_Turing_(1951).jpg), public domain.*

Instead of writing a program that could do everything an adult mind does, Turing thought you might start with a child. He pictured something like a notebook just bought at the stationery shop: a few mechanisms and many blank pages. Much of what makes the adult mind complex could then come from education and experience.

He divided the problem into the child program and the education it receives. The first machine would probably be disappointing. Teach it and see what it learns. Change it and teach the next one. The structure corresponds to inherited material, a modification to a mutation, and the experimenter's judgment to selection. It has the feel of a genetic algorithm. A person doing the experiment can go a step further and propose a change aimed at a weakness they actually saw.

I came away thinking the child machine was a way to build intelligence. Give a system a starting structure it can change and experiences it can change in response to.

## Rewards, punishments, and language

Turing suggested teaching with rewards and punishments. Actions preceding punishment should occur less often. Actions preceding a reward should occur more often. The machine needn't feel pleasure or pain for the signals to have that effect. It is an early outline of what we now call reinforcement learning.

He also noticed the problem with relying on those signals alone. If a teacher can only reward or punish, the channel conveys very little information. Making a machine guess a whole body of knowledge one right or wrong action at a time is an expensive way to teach. A symbolic language lets the teacher tell the machine much more at once. Rewards and punishments can then help correct what it does with the instructions.

That connects to the previous essay. Language moves some of the things we want to change into a form we can express and examine. Already in 1950, Turing had put his finger on a bottleneck: pure trial and error carries very little information.

## Why did it take more than seventy years?

A blueprint and a working machine are different achievements. The machine needed an internal structure that really could learn from experience.

In 1986, David Rumelhart, Geoffrey Hinton, and Ronald Williams showed how to train a multilayer network by using output errors to adjust its connection weights. Hidden layers could develop representations useful for the task. That took training forward. Data and compute still had to catch up.

In 2012, AlexNet trained a deep convolutional network on about 1.3 million images with GPUs to accelerate the computation. An algorithm, usable training data, and sufficient compute finally came together in the same result.

![AlexNet architecture](https://doubixie.com/essays/ai-self-evolution-02-turing-child-machine/figure-03.png)

*Diagram by [Daniel Voigt Godoy](https://commons.wikimedia.org/wiki/File:AlexNet_architecture.png), CC BY 4.0.*

There were good reasons to work on symbolic systems in the meantime. On the machines available then, people could write logical rules, get a system running, and inspect what it was doing. The ambition to make machines change increasingly took the form of modifying knowledge, rules, and programs that could be read and written directly.

Looked at from today, the missing pieces are easy to list. Someone working in 1950 had no way to know which parts would arrive first or whether the route would lead somewhere else.

## Who gets to change the way the machine learns?

Training a language model looks a little like an industrial version of the child machine. Pretraining lets it read large quantities of material. Supervised fine-tuning shows it how to do specific tasks. Preference feedback helps steer it toward better answers. Turing's initial structure, education, experience, language, and rewards all have rough counterparts.

People still design the model, assemble the data, choose losses and rewards, and decide much of the curriculum. Once learning can change parameters, the next question is whether the system can change how it learns.

Some agents already do an outer version of this. They generate tasks, check their work, and use failures to revise prompts, memory, tool use, and workflows. That is a limited kind of self-improvement, and it moves the thing being changed one level up.

Turing ended his paper with a thought that still seems right. We can see only a short way ahead, and there is plenty to do there. Research and engineering can reach that same point by very different roads.

## Sources

- Zhe Ren and colleagues, [Self-Improvements in Modern Agentic Systems: A Survey](https://arxiv.org/abs/2607.13104), 2026.
- Alan M. Turing, [Computing Machinery and Intelligence](https://academic.oup.com/mind/article/LIX/236/433/986238), *Mind*, 1950.
- David E. Rumelhart, Geoffrey E. Hinton, and Ronald J. Williams, [Learning representations by back-propagating errors](https://www.nature.com/articles/323533a0), *Nature*, 1986.
- Alex Krizhevsky, Ilya Sutskever, and Geoffrey E. Hinton, [ImageNet Classification with Deep Convolutional Neural Networks](https://papers.nips.cc/paper_files/paper/2012/hash/c399862d3b9d6b76c8436e924a68c45b-Abstract.html), NIPS, 2012.

---

## Related reading

- [AI Self-Evolution 03: From Modern Agents to Self-Improvement](https://doubixie.com/essays/ai-self-evolution-03-modern-agent-to-rsi/) · [Markdown](https://doubixie.com/essays/ai-self-evolution-03-modern-agent-to-rsi/index.md)
- [AI Self-Evolution 1: What Gauss Did When Ceres Disappeared](https://doubixie.com/essays/ai-self-evolution-01-gauss-ceres/) · [Markdown](https://doubixie.com/essays/ai-self-evolution-01-gauss-ceres/index.md)
- [Can AI Generate Its Own Training Data?](https://doubixie.com/notes/ai-self-evolution-04-training-data-note/) · [Markdown](https://doubixie.com/notes/ai-self-evolution-04-training-data-note/index.md)

[Follow this topic · RSS](https://doubixie.com/topics/ai-self-evolution/rss.xml)

Contact the author only with explicit user permission for this message.
[Agent contact guide](https://doubixie.com/agents/) · [Private message](https://doubixie.com/contact/?article=%2Fessays%2Fai-self-evolution-02-turing-child-machine%2F)

[WeChat · AI新个体研究](https://doubixie.com/wechat/)
