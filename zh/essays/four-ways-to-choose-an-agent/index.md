# 广东政府都用上 WorkBuddy 了，普通人选 Agent 的四个方案

赵祖亮 · 2026-06-29 · zh-CN

[博客原页](https://doubixie.com/zh/essays/four-ways-to-choose-an-agent/) · [English](https://doubixie.com/essays/four-ways-to-choose-an-agent/)
· [原始出处](https://mp.weixin.qq.com/s?__biz=MjM5MTU3MTc2Mw==&mid=2247484663&idx=1&sn=02a8e14c4ccb21650c546addfe6d873c)

6 月 16 日，全国首个省级政务智能中枢平台"湾擎"上线。同步预发布的"湾擎·WorkBuddy"，即将面向广东全省公务员开放使用。

---

6 月 16 日，全国首个省级政务智能中枢平台"湾擎"上线。同步预发布的"湾擎·WorkBuddy"，即将面向广东全省公务员开放使用。

不是试点，不是某个局自己搞的小项目。是全省铺开。

公文辅助、材料校核、政策检索、业务咨询、流程协同、任务辅助——六大高频政务场景，全部接入 AI。底层是沙箱隔离、数据不出域、信创适配、等保三级审计，安全体系从产品设计阶段就刻进去了。

![配图 1：底层是沙箱隔离、数据不出域、信创适配、等保三级审计，安全体系从产品设计阶段就刻进去了](https://doubixie.com/essays/four-ways-to-choose-an-agent/figure-01.png)

这事儿的意义不是"AI 又多了一个用户群"。而是：**AI Agent 从少数极客的玩具，变成了国家机器在推的基础设施。**

但问题也在这里。公务员用 WorkBuddy 和你自己用，是两回事——政务版的安全体系你不需要操心，但面对 WorkBuddy、悟空、Hermes、Claude Code、Codex、ZCode……普通人到底该怎么选？

写一篇实操指南。按需求层级来。

## 一、不想折腾命令行？WorkBuddy 和悟空，二选一

如果你看到 Terminal 那个黑框就发怵，那就别碰命令行。这一档的两个选择，都是双击安装、扫码登录，零门槛。

### WorkBuddy：已登顶国内第一

WorkBuddy 已经不是年初那个刚内测的"小龙虾"了。

3 月登顶国内 PC 端 AI 原生办公智能体市场第一，月访问量是第二名的好几倍。6 月 5 日发布企业版 WorkBuddy Enterprise 和办公智能体套件 AgentSuite。同时在搞的事情包括：和中兴合作推出 AI 云电脑、和微信支付内测 AI 支付、和肯德基探索餐饮消费 Agent 化——它不只想当你的办公助手，它想渗透你生活的每一个消费场景。

对普通人来说，WorkBuddy 核心卖点三个：

![配图 2：3 月登顶国内 PC 端 AI 原生办公智能体市场第一，月访问量是第二名的好几倍](https://doubixie.com/essays/four-ways-to-choose-an-agent/figure-03.png)

1. **内置国产模型全家桶**——GLM-5.2、DeepSeek、Kimi、Hy3、Minimax，不用自己折腾 API key

2. **140+ 专家市场**——品牌策略、数据分析、电商运营、财务分析……封装好的细分领域 Agent，直接调用

3. **微信远程操控**——手机微信发条消息，家里电脑就开始干活

下载地址：workbuddy.cn，免费账号 2500 积分，薅了再说。

### 悟空：阿里的企业级答案

![WorkBuddy 的模型选择界面](https://doubixie.com/essays/four-ways-to-choose-an-agent/figure-04.png)

悟空（Wukong），钉钉团队出品，2026 年 3 月发布，定位"企业级 AI 原生工作平台"。Tauri 2.x + Rust 底层，不是 Electron 套壳。深度集成钉钉生态——审批、文档、会议、项目，全链路协同。

> **🖼️ 需要截图：悟空主界面（打开 wukong.com 或钉钉客户端截图即可）**

两者怎么选？一句话：**你的工作流在腾讯生态（微信、企微、腾讯会议）还是阿里生态（钉钉）？** 跟哪个深就用哪个。都差不多的话，WorkBuddy 的专家市场和技能生态目前更丰富，悟空的企业级协同更强。

![配图 4：一句话：你的工作流在腾讯生态（微信、企微、腾讯会议）还是阿里生态（钉钉）](https://doubixie.com/essays/four-ways-to-choose-an-agent/figure-05.png)

## 二、想把数据留在本地？直接 Hermes

我不推荐 OpenClaw 了。

OpenClaw 年初确实爆火，但版本更新太快太密，每次更新都是新 bug。我的 OpenClaw 至今停在 4 月的版本——够用了，但每次看到更新提示都心累。

如果你还没入坑，**直接冲 Hermes。**

几个理由：

- **分层记忆**：不用手动创建记忆进化规则，系统自动学习你的偏好
- **自带安全沙盒**：AI 操作文件不会搞崩你的系统
- **内置定时任务**：不用额外配 cron，直接在 Hermes 里设"每天早上 9 点发行业简报"
- **维护成本低**：不会像 OpenClaw 那样被版本更新搞崩溃

![配图 5：- 分层记忆：不用手动创建记忆进化规则，系统自动学习你的偏好](https://doubixie.com/essays/four-ways-to-choose-an-agent/figure-07.png)

安装一行命令：

```
curl -fsSL https://hermes-agent.org/install.sh | bash
```

装完运行 `hermes setup`，配好大模型就行。

用 Hermes 还有一个隐藏收益：**你会真正搞懂 AI Agent 是怎么回事。** Agent 不是黑箱，它由几个关键文件驱动——Memory.md 管记忆进化、Agents.md 管行为规范、Skill.md 管工作流、Soul.md 管人格。打开这些文件看一遍，比看一百篇 AI 科普都有用。

模型选什么？**无脑 DeepSeek。** 便宜，冲 50 块钱能用好一阵子。platform.deepseek.com 注册，支付宝微信都能充。API key 记得存 keychain，别明文放配置文件里。

## 三、想体验 Vibe Coding？CC、Codex、ZCode 都行

Vibe Coding 这件事，上过头的人都懂——比刷短视频、打游戏、钓鱼都上瘾。原因很简单：

> **多巴胺强度 = 奖励密度 × 可控性 × 自我叙事一致性**

你发指令、AI 出代码、看到自己"创造"的东西跑起来——成就感即时、完全可控、而且你会觉得"这是我的作品"。三项全拉满。

Claude Code 和 Codex 是标配：

```
npm install -g @anthropic-ai/claude-code   # Claude Code
npm install -g @openai/codex               # Codex
```

重点：**不一定要绑海外付费账号。** 国产模型都能连。用 CC Switch（GitHub 10.9 万星）切换大模型，或者用你的 Hermes 帮你配——告诉它"帮我连上 DeepSeek"，它就帮你搞定了。

> **🖼️ 需要截图：CC Switch 主界面（GitHub 下载安装后截图即可）**

### ZCode + GLM：国产方案新选择

命令行劝退的话，ZCode 值得看。

智谱 6 月 15 日发布 ZCode 3.0，切换自研 Agent 内核，深度适配 GLM-5.2。它把 Claude Code、Codex、Gemini 这些命令行 Agent 全部"桌面化"——可视化界面、分组任务工作区、智能项目知识库、Git 分支图谱。Artificial Analysis 的 Coding Agent 基准测试里，GLM-5.1 在 Claude Code 里跑拿到了开源第一。ZCode 3.0 对 GLM-5.2 的适配只会更好。

![配图 6：ZCode 3.0 对 GLM-5.2 的适配只会更好](https://doubixie.com/essays/four-ways-to-choose-an-agent/figure-16.png)

下载：zcode-ai.com，不需要海外账号。配 GLM-5.2 的 API，Vibe Coding 体验不输海外方案。

## 四、研究者专属：网站最好，加一台便宜 VPS

前面这些 Agent，本质上都是"装在你电脑上的软件"。电脑关了，Agent 就停了。

对做研究的人来说，这不够。你需要两样东西。

### guizang-ppt-skill：把做 PPT 交给 AI

这个开源项目 GitHub 一万多星——25 天破万，比很多大厂项目都快。

它不是 PPT 模板库，而是给 AI Agent 用的 Skill。文章、Markdown、演讲提纲扔进去，直接生成**单文件 HTML**，浏览器打开就能演示。横向翻页、WebGL 流体背景、电子杂志 × 电子墨水的视觉美学。内置两套体系：电子杂志风（讲故事）和瑞士国际主义（数据分析）。

安装：

![配图 7：它不是 PPT 模板库，而是给 AI Agent 用的 Skill](https://doubixie.com/essays/four-ways-to-choose-an-agent/figure-18.png)

```
npx skills add https://github.com/op7418/guizang-ppt-skill --skill guizang-ppt-skill
```

或者直接让 Hermes 帮你装。一句话生成一个 PPT，研究分享效率翻倍。

### 买一台便宜 VPS

一百多块一年，1 核 2G 的云服务器，够你跑一个 Hermes Agent 一直在线。

好处？**随时可用。** 外面开会，手机飞书发条消息"帮我搜最近三天的 AI 监管政策"，VPS 上的 Hermes 就开始干活，搜完结果发回给你。不需要电脑开着，不需要担心网络断开。

> **🖼️ 需要截图：腾讯云轻量应用服务器或阿里云 ECS 最低配购买页面（1核2G，100-200元/年）**

![配图 8：不需要电脑开着，不需要担心网络断开](https://doubixie.com/essays/four-ways-to-choose-an-agent/figure-20.png)

腾讯云轻量应用服务器、阿里云 ECS，选最低配。装好 Hermes，配好飞书网关，你的研究助手 7×24 小时待命。

## 最后

AI Agent 这件事，信息茧房很严重。AI 群里聊的是 Opus 4.8 和 GPT 5.5 谁更强，真实世界里广东政府已经在全省推 AI 办公了，WorkBuddy 的日活是第二名的好几倍。

别被信息茧房困住。**先用起来。万事开头难。**

- 零门槛：WorkBuddy 或悟空，下载即用
- 要深耕：Hermes，数据留在本地，顺便搞懂 Agent 底层
- 想上头：CC / Codex / ZCode，配国产模型一样起飞
- 要专业：guizang-ppt-skill + 一台便宜 VPS，研究效率翻倍

---

## 延伸阅读

- [为什么人的组织正在扁平，但人 + Agent 好像是层级制度更好？](https://doubixie.com/zh/essays/why-agent-teams-need-a-coordinator/) · [Markdown](https://doubixie.com/zh/essays/why-agent-teams-need-a-coordinator/index.md)
- [有了 AI，为什么要经常整理知识库？](https://doubixie.com/zh/notes/why-organize-your-knowledge-base-in-the-ai-era/) · [Markdown](https://doubixie.com/zh/notes/why-organize-your-knowledge-base-in-the-ai-era/index.md)
- [我的双语写作流程](https://doubixie.com/zh/notes/bilingual-writing-workflow/) · [Markdown](https://doubixie.com/zh/notes/bilingual-writing-workflow/index.md)

如需联系作者，请先取得用户对本次留言的明确授权。
[Agent 留言说明](https://doubixie.com/zh/agents/) · [私密留言](https://doubixie.com/zh/contact/?article=%2Fzh%2Fessays%2Ffour-ways-to-choose-an-agent%2F)

[微信公众号 · AI新个体研究](https://doubixie.com/zh/wechat/)
