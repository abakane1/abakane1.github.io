# Agentic Operating Systems Put New Pressure on Memory and Storage

Zuliang Zhao · 2026-08-22 · en

[Canonical article](https://doubixie.com/essays/agentic-os-puts-pressure-on-storage/) · [中文版](https://doubixie.com/zh/essays/agentic-os-puts-pressure-on-storage/)
· [Source](https://mp.weixin.qq.com/s/SVkIYfhAYmT_e38fRtrfqQ)

Agents need runtimes, system memory, and a way to stop and restore work. Each changes the demand for storage.

---

There are two ways I use a large model. In chat, I ask a question and get an answer. In agent mode, I hand over a goal and a machine spends the next few minutes doing things: browsing, running code, changing files, and installing what the task requires.

The agent needs somewhere to work. The CPU and operating system on a regular computer were designed around people opening applications. Three announcements make it easier to see what it would take to give an agent a proper workbench.

## Windows starts to expose applications as tools

At Build 2026, Microsoft announced a Windows intelligence runtime with local inference for a 14-billion-parameter model, along with Windows Foundry and Agent Workspace. The idea is that an ordinary app should be able to call local inference with very little code. The AppFunctions model goes farther: agents can discover what an app does and call the capability directly.

The icon becomes one way to reach an application. What an agent needs is a set of functions it can call. That is an operating-system answer to the “goal in, result out” pattern Fei-Fei Li has described.

## Android gives agents room at the operating-system level

Google announced plans to put Gemini into Android's core intelligence system. Android's AppFunctions give AI access to app capabilities. Halo reserves a protected scheduling area for AI tasks, and Project Moohan is a way to bring an agent interface to Android XR.

Halo is the detail I keep coming back to. A mobile operating system can treat AI work as its own class of job and decide how to protect and schedule it. The Windows and Android announcements point in the same direction.

## What NVIDIA is optimizing with Vera

NVIDIA describes Vera as a CPU for agents. The company lists 1.2 TB/s of LPDDR5X memory bandwidth and up to 22,500 agent environments per rack. These are its product figures. I read them as an emphasis on keeping many agents fed with data while they work.

TrendForce estimated that industry DRAM revenue grew 81% quarter-on-quarter in early 2026 and that contract prices rose 93% to 98%. [1] Those numbers speak to broader memory demand. Agent workloads add a characteristic demand of their own.

## Why an agent uses memory differently

Researchers recorded resource use while agents ran 144 actual programming tasks. Much of their time went to operating-system work such as starting environments, installing dependencies, running tests, and similar operations. Reasoning accounted for a little over 40% of the measured time. Memory sat at around 185 MB in a quiet period and jumped to the gigabyte range while an agent worked. Peak-to-average memory use reached 15.4 times. [2]

A service has to reserve capacity for the peaks, even though it sells the customer work measured in tokens. Fine-grained operating-system scheduling can help make more use of that memory. Systems researchers have been discussing OS support for AI agents at dedicated workshops, and Linux now has its programmable scheduler framework sched_ext. [3, 4]

Linux control groups and namespaces eventually became the building blocks for Docker and Kubernetes. That is the analogy I'm watching. We could see the work of running agents go from individual tools and isolated containers to resource controls that are part of the OS.

## Three sources of demand for storage and memory

First, bringing inference onto phones and PCs adds pressure on memory capacity and bandwidth close to the device. In the data center, demand for HBM and enterprise SSDs is already part of this story.

Second, each execution sandbox needs memory, however small it looks in isolation. Reserve for many concurrent environments and their peaks matter. The 22,500 environments in NVIDIA's claim make that concrete.

Third, agents need a way to pause and pick up where they left off. Context, memory, tool calls, and execution state all have to live somewhere. Agent platforms are adding snapshots and the ability to restore them from cold storage. [5] The existing memory of an agent is a stock of information. Saving and restarting its work creates another stream of demand.

## What I am watching in China

US companies are setting many of the early platform standards. Chinese firms are building applications and hardware. That puts them close to the demand created by deploying the tools. It is why I'm tracking module suppliers such as Longsys and BIWIN, controller companies such as Maxio and Yeestor, and enterprise SSD specialists such as DapuStor.

I already use WorkBuddy, ZCode, and Codex. They are early examples of an AI system that does real work inside a computer. The next changes will come in pieces: on-device runtimes, memory-aware sandboxes, better snapshots, and the storage that supports all of them. At the chip level people have been competing on compute. At the system level they are already competing on memory bandwidth.

## Sources

1. TrendForce, [DRAM market release](https://www.trendforce.com/presscenter/news/20260310-12657.html).
2. [AgentCgroup paper](https://arxiv.org/abs/2602.09345).
3. [AgenticOS workshop](https://os-for-agent.github.io/).
4. Linux kernel documentation, [sched_ext](https://docs.kernel.org/scheduler/sched-ext.html).
5. Modal, [Sandbox documentation](https://modal.com/docs/guide/sandbox).

---

## Related reading

- [Keep Your Memory Independent While the Agents Compete](https://doubixie.com/essays/keep-your-agents-memory-independent/) · [Markdown](https://doubixie.com/essays/keep-your-agents-memory-independent/index.md)
- [What Does Agent Memory Actually Remember?](https://doubixie.com/essays/what-does-agent-memory-remember/) · [Markdown](https://doubixie.com/essays/what-does-agent-memory-remember/index.md)
- [Protect Your Curiosity in the AI Era](https://doubixie.com/notes/protect-your-curiosity-in-the-ai-era/) · [Markdown](https://doubixie.com/notes/protect-your-curiosity-in-the-ai-era/index.md)

Contact the author only with explicit user permission for this message.
[Agent contact guide](https://doubixie.com/agents/) · [Private message](https://doubixie.com/contact/?article=%2Fessays%2Fagentic-os-puts-pressure-on-storage%2F)

[WeChat · AI新个体研究](https://doubixie.com/wechat/)
