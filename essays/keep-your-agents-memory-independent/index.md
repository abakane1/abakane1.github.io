# Keep Your Memory Independent While the Agents Compete

Zuliang Zhao · 2026-08-30 · en

[Canonical article](https://doubixie.com/essays/keep-your-agents-memory-independent/) · [中文版](https://doubixie.com/zh/essays/keep-your-agents-memory-independent/)
· [Source](https://mp.weixin.qq.com/s/Nwyx3oEzD1CkxNr_u5JAmg)
· [Topic guide](https://doubixie.com/topics/working-with-agents/)

Tools come and go. I want each one to start with the relevant parts of a history I control.

---

Doubao Work just joined WorkBuddy and Qwen Office in the market for office agents. They all make a similar promise: give them research, documents, spreadsheets, or slides, and they can do the work.

![Xinhua coverage of the Doubao Work launch](https://doubixie.com/essays/keep-your-agents-memory-independent/figure-01.png)

I have seven agents installed: Codex, ZCode, DSH, WorkBuddy, Hermes, Claude Code, and Doubao Work. One writes good code today. Another may be better at a long document tomorrow. The next product might be the first one that really connects office work with company knowledge. I'm willing to try them while those strengths are still moving around. I want my memory to stay somewhere I control.

## Give the agents a memory they can share

Work with an agent for a while and it learns how you write, where a project stands, and which plans you already rejected. Leave all of that in one product and you have to introduce yourself again each time you move. Keep a copy with each agent and you can end up with seven versions of yourself. One has the latest project. Another still knows an error you corrected months ago.

I now keep a shared memory service outside those products. An agent gets the part it needs for the job, under my control. I mainly achieve that through task-based recall. This is still a way of working, and finer-grained permissions are unfinished. Sensitive material belongs in an isolated user space. I don't rely on an agent to decide which private records it should leave alone.

When a new agent starts, it reads the parts related to the task. When it finishes, it can write back a lasting preference, a decision, or a lesson the next one can use.

## A knowledge base for people and a memory for agents

A personal knowledge base is a place where I open documents, connect notes, and step back to see what I've been following. AI can read Markdown. Its own best way of finding and using context may look different from the way I browse those files.

The humanoid Tiangong Omni gave me an analogy. It won its category in the 400 metres, but what people remembered was how it ran with both hands beside its face. The team had first taught it to swing its arms. In simulation it found a gait that put less demand on the shoulders and used its waist and torso for balance. It looks odd to a person. It suits the machine.

![Tiangong Omni uses its distinctive running gait in footage from the Beijing science and technology authorities](https://doubixie.com/essays/keep-your-agents-memory-independent/figure-02.gif)

A memory designed for an agent can have its own order of reading, size of retrieved context, and way of recording what happened. I can keep the notebooks I want to explore myself.

## What I use today

I chose OpenViking, an open-source project maintained by ByteDance's Volcano Engine Viking team. It supports self-hosting, local models through Ollama, and offline deployment once the dependencies and model are available. There is no software license charge for the open-source edition.

![The OpenViking Studio interface from the project's public GitHub materials](https://doubixie.com/essays/keep-your-agents-memory-independent/figure-03.png)

OpenViking supports separate tenants and users. My own agents have distinct names and use the same memory service. Codex can record an experience Hermes later needs. Hermes can leave something DSH or ZCode picks up for the next job. One agent described me as a technically minded think-tank researcher “armed to the teeth with AI.” I laughed, but it gave me a sense of how the agents were reconnecting to the same history.

That setup is for agents I use myself. Family, colleagues, and customers need separate data boundaries.

## Where I keep the complete record

I still use Obsidian for full papers, documents, project materials, and the links I make between them. The agent starts with relevant background from memory, then goes to the original document when it needs the evidence. I write durable choices and corrections back to memory. Methods that keep working can become a skill.

Shared memory can still be redundant, stale, or inconsistent. An old error can survive alongside its correction and come back first in a search. Keeping it useful takes checking the underlying material and updating the record. For now, I prefer to keep that record in my hands and give each of the seven agents what it needs.

---

## Related reading

- [Don’t Turn Agent Work Into a Live Stream](https://doubixie.com/essays/dont-turn-agent-work-into-a-live-stream/) · [Markdown](https://doubixie.com/essays/dont-turn-agent-work-into-a-live-stream/index.md)
- [What Does Agent Memory Actually Remember?](https://doubixie.com/essays/what-does-agent-memory-remember/) · [Markdown](https://doubixie.com/essays/what-does-agent-memory-remember/index.md)
- [Agentic Operating Systems Put New Pressure on Memory and Storage](https://doubixie.com/essays/agentic-os-puts-pressure-on-storage/) · [Markdown](https://doubixie.com/essays/agentic-os-puts-pressure-on-storage/index.md)

[Follow this topic · RSS](https://doubixie.com/topics/working-with-agents/rss.xml)

Contact the author only with explicit user permission for this message.
[Agent contact guide](https://doubixie.com/agents/) · [Private message](https://doubixie.com/contact/?article=%2Fessays%2Fkeep-your-agents-memory-independent%2F)

[WeChat · AI新个体研究](https://doubixie.com/wechat/)
