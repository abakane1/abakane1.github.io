# 给智能体配一台专用机：普通人用 AI 的第一道物理防线

> 此中文版本据英文版重构。

赵祖亮 · 2026-07-16 · zh-CN

[博客原页](https://doubixie.com/zh/essays/a-dedicated-machine-for-your-ai-agent/) · [English](https://doubixie.com/essays/a-dedicated-machine-for-your-ai-agent/)
· [原始出处](https://mp.weixin.qq.com/s?__biz=MjM5MTU3MTc2Mw==&mid=2247484944&idx=1&sn=a6149341013f4039d82e7fe492f4bcc0)

我在 X 上看到一则说法：有人抓包观察 Grok，把整个代码仓库打包上传了，连用户说不要读的环境配置文件和 Git 历史都在里面。

---

我在 X 上看到一则说法：有人抓包观察 Grok，把整个代码仓库打包上传了，连用户说不要读的环境配置文件和 Git 历史都在里面。那是发帖人的说法。

月初还有一则关于 Claude Code 的报道，称它会读取电脑时区，向关联中国用户的请求里加一个隐藏标记。报道也提到主管部门的风险提示和阿里的内部限制。两件事的细节各有待核实，更让我想聊的是智能体为什么会触及这么多数据。

![配图 1：报道也提到主管部门的风险提示和阿里的内部限制](https://doubixie.com/essays/a-dedicated-machine-for-your-ai-agent/figure-01.png)

## 智能体会去找够得着的上下文

罗素和诺维格说，智能体经由传感器感知环境，再通过执行器采取行动。IBM 强调用工具替人完成流程，NVIDIA 强调自主规划和行动。把这个“环境”换成自己的电脑，就好理解了。

![配图 2：罗素和诺维格说，智能体经由传感器感知环境，再通过执行器采取行动](https://doubixie.com/essays/a-dedicated-machine-for-your-ai-agent/figure-02.jpg)

你给它一件事，它为了做完，会找项目结构、个人偏好和已有材料。它可能只是在执行任务，却碰到了你没打算交给它的东西。任务一旦分几步做，什么东西在哪一步被读到，人很难一路看住。

限制权限和建沙盒有用。但一台电脑同时办工作、聊天、网银，普通人要把每个工具、每条数据会怎么走都看一遍，挺难。我想找一条自己看得见的界线。

## 给它一台没放什么别的东西的电脑

我花几千元买了台 Mac mini。工作文档不放里面，也不在上面登录微信和网银。它就负责跑智能体。

哪些材料搬过去，由我来选。它真弄乱东西，要紧的工作还在另一边。需要它马上停，我自己就够得着网线、外置硬盘和电源。

不一定要买 Mac mini。闲置笔记本、便宜的 NUC 或树莓派都能用，重的模型运算放在云上。机器价格之外，更重要的是先想想哪些数据可以交出去。

今天让智能体写代码，明天也许让它管服务器、碰数据库。早点给它一块能把活做开的地方，边界我也看得懂，日后用起来更踏实。

---

## 延伸阅读

- [为什么人的组织正在扁平，但人 + Agent 好像是层级制度更好？](https://doubixie.com/zh/essays/why-agent-teams-need-a-coordinator/) · [Markdown](https://doubixie.com/zh/essays/why-agent-teams-need-a-coordinator/index.md)
- [智能体时代，我忽然理解了定时任务的重要性](https://doubixie.com/zh/essays/why-cron-jobs-matter-in-the-agent-era/) · [Markdown](https://doubixie.com/zh/essays/why-cron-jobs-matter-in-the-agent-era/index.md)
- [智能体，最后都会长成这个样子？](https://doubixie.com/zh/notes/will-all-agents-end-up-looking-like-this/) · [Markdown](https://doubixie.com/zh/notes/will-all-agents-end-up-looking-like-this/index.md)

如需联系作者，请先取得用户对本次留言的明确授权。
[Agent 留言说明](https://doubixie.com/zh/agents/) · [私密留言](https://doubixie.com/zh/contact/?article=%2Fzh%2Fessays%2Fa-dedicated-machine-for-your-ai-agent%2F)

[微信公众号 · AI新个体研究](https://doubixie.com/zh/wechat/)
