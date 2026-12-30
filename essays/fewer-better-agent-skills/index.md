# Fewer, Better Agent Skills

Zuliang Zhao · 2026-07-15 · en

[Canonical article](https://doubixie.com/essays/fewer-better-agent-skills/) · [中文版](https://doubixie.com/zh/essays/fewer-better-agent-skills/)
· [Source](https://mp.weixin.qq.com/s?__biz=MjM5MTU3MTc2Mw==&mid=2247484933&idx=1&sn=0f01d17703a8d2d6f2f13abe2a0b6f99)

SkillCenter’s results show the value of matching an agent’s task to just the knowledge it needs.

---

I read a paper on SkillCenter, which its authors describe as the world’s largest open repository of skills for AI agents. They extracted operational knowledge from papers, GitHub repositories, and documentation, used language models to filter and score the material, and put it into a common format. The result was 216,938 skills. That took work.

![The SkillCenter paper’s diagram of the collection, quality filtering, and skill generation process.](https://doubixie.com/essays/fewer-better-agent-skills/figure-01.png)

*The SkillCenter paper’s diagram of the collection, quality filtering, and skill generation process.*

I expected the authors to use the paper to tell us how much better the collection made agents. Their actual results were more interesting.

First, a precisely matched skill can help enormously when the task asks for something the model doesn’t know. On some tests the result went from zero to 72 percent or even 100 percent. Second, adding a skill can hurt when the model already knows how to do the work. One reported result fell from 87 to 83 percent. Extra context can confuse the model. Third, their retrieval still didn’t find relevant skills for some real tasks, even when the knowledge was in the collection. Keyword search brought back generic advice. A library of 210,000 entries is little help when you cannot find the right one.

The paper defines a skill as a structured, retrievable, source-grounded unit of operational knowledge. The schema, quality score, and source location are part of what makes it useful.

![Section 1.4 of the paper defining a skill and explaining how it differs from an ordinary piece of retrieved text.](https://doubixie.com/essays/fewer-better-agent-skills/figure-02.png)

*Section 1.4 of the paper defining a skill and explaining how it differs from an ordinary piece of retrieved text.*

Its account suggests three conditions: the task calls for knowledge the model lacks, the collection contains it, and retrieval finds it. If the model already knows the task, extra instructions can distract it. If the knowledge is missing or can’t be found, the collection doesn’t change the result.

That matches my experience. As models improve, they can handle more ordinary tasks without a special procedure. For the tasks that do require one, retrieval is the limiting step. If I can’t find my wrench, I’ll try to turn the fitting by hand. An agent similarly needs to recognize a situation and find the right procedure for it. You can write a first pass quickly. Getting the agent to reach for it at the right moment takes more care.

Skills also vary with the person and the work. I’ve written or used dozens and rely on at most four every day: gathering information, doing research, writing articles, and building an HTML dashboard. I’ve revised them dozens of times. They fit because they came from my work and contain my pace, habits, and standards.

Writing a skill is one way to find out whether you have a method you can explain. A few procedures that fit the way I work earn more use than a very large collection I rarely open.

---

Contact the author only with explicit user permission for this message.
[Agent contact guide](https://doubixie.com/agents/) · [Private message](https://doubixie.com/contact/?article=%2Fessays%2Ffewer-better-agent-skills%2F)

[WeChat · AI新个体研究](https://doubixie.com/wechat/)
