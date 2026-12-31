# 大厂把 AI 收拢之后，能给技术多少时间？

赵祖亮 · 2026-12-14 · zh-CN

[博客原页](https://doubixie.com/zh/essays/how-much-time-will-big-tech-give-ai/) · [English](https://doubixie.com/essays/how-much-time-will-big-tech-give-ai/)
· [原始出处](https://mp.weixin.qq.com/s/WR181P66RA3LCmj2vEBjcD3UFFG0KEEjl2h61437ZTGWSA1G4No6erBMn82m3d6CPg82FEoO3xi)

字节、阿里、腾讯、小米都在调整 AI 业务。回看微软的手机和云计算两条路，我更关心季度指标落空时，研发团队还能不能把上一轮实验接着做下去。

---

你好，我是赵祖亮。

前两天刚好接受了采访，其中聊到最近互联网大厂密集调整 AI 组织架构的事。

![采访画面](https://doubixie.com/essays/how-much-time-will-big-tech-give-ai/figure-01.jpg)

*图1｜采访画面。*

聊聊顺着这个问题反复琢磨的几件事。

---

那这之前，还是先把这几家大厂的真实动作都过一遍。

这周动静最大的是字节和阿里。

12 月 8 日，字节跳动宣布新一轮组织架构调整：在各业务线相对独立运营的基础上，将抖音、TikTok、头条、番茄小说和红果短剧等信息平台的产品战略、研发和算法按职能统一整合；AI 这边，由 CEO 梁汝波兼任大模型部门 Seed Model 负责人，“创造力服务平台”负责人谭待直报梁汝波，同时虚线汇报给张利东、周受资，以加强企业 AI 业务协同[1]。据《每日经济新闻》报道，抖音原业务负责人韩尚佑转向负责 AI 新业务孵化[2]。

![字节跳动 CEO 梁汝波在公司全员会现场](https://doubixie.com/essays/how-much-time-will-big-tech-give-ai/figure-02.png)

*图2｜字节跳动 CEO 梁汝波在公司全员会现场（图源：澎湃新闻）*

紧接着第二天，12 月 9 日，阿里巴巴集团 CEO 吴泳铭发布全员信，宣布在 Alibaba Token Hub 事业群下成立企业 AI 事业部，纳入千问办公、钉钉、Qoder、瓴羊团队及其负责的企业级软件产品，由陈宇森整体统筹；丁宇负责千问办公和 Qoder 的产研，向陈宇森汇报，技术线上同时向集团 CTO 吴泽明汇报；朋新宇在原有职责基础上组建新的技术服务团队，同样向陈宇森汇报，拟为企业客户提供统一方案[3]。

![阿里巴巴集团副总裁、千问办公 CEO 陈宇森亮相 2026 云栖大会现场](https://doubixie.com/essays/how-much-time-will-big-tech-give-ai/figure-03.png)

*图3｜阿里巴巴集团副总裁、千问办公 CEO 陈宇森亮相 2026 云栖大会现场（图源：新浪财经，2026 年 9 月 23 日）*

把时间线往前拉，腾讯和小米其实都有动作。

11 月 16 日，腾讯公开的总办 LinkTime 现场笔记里，提出“心态归零”“打破山头”，让组织更扁平、以小团队为作战单元，并判断未来对管理岗的需求可能下降[4]。更早之前，技术线已经开始收拢：姚顺雨于 2025 年 12 月获任首席 AI 科学家并兼管 AI Infra 部和原大语言模型部，2026 年 7 月负责合并后的基础模型部；据投资界转载的 ZFinance 报道，9 月他又兼任 AI Data 部负责人，覆盖了混元大模型研发的核心环节[5]。

![腾讯首席 AI 科学家姚顺雨](https://doubixie.com/essays/how-much-time-will-big-tech-give-ai/figure-04.jpg)

*图4｜腾讯首席 AI 科学家姚顺雨（图源：财新网，2025 年 12 月 18 日）*

小米这边，据 36 氪今年 7 月报道，小爱同学背后的技术体系被拆分为三块——由罗福莉负责的 MiMo 团队提供基础模型，2025 年底曾转向智能体算法的栾剑团队接手小爱云端工程化，手机、汽车等业务的 OS 团队承接端侧能力[6, 7]。据《晚点 LatePost》消息，罗福莉在今年 9 月获晋升 22 级[8]。

![小米 MiMo 大模型负责人罗福莉在小米人车家全生态合作伙伴大会现场](https://doubixie.com/essays/how-much-time-will-big-tech-give-ai/figure-05.png)

*图5｜小米 MiMo 大模型负责人罗福莉在小米人车家全生态合作伙伴大会现场（图源：澎湃新闻）*

把这四家的动作放在一起看，其实各自落子并不完全一样：字节把一部分关键决策收上去，阿里把企业软件团队并起来，腾讯强调扁平化和收拢核心研发，小米则是共用模型底座的同时把端侧能力交回手机和汽车团队。

但背后碰到的，是 AI 时代绕不开的一道题：算力和基础模型是重资产、长周期投入，再按过去各自为战的事业群方式画地为牢，算力分散、数据割裂，很难跑出合力。

但是，我更在意的，是调完组织之后能不能真正落到专业的人干专业的事——共用的算力和模型怎么统筹，离用户最近的团队又能自己决定什么；做模型和做产品的人，能不能都少一点跨部门协调和内耗，多一点时间把专业的事干透。

---

顺着这轮密集调整往下想，我心里是担忧的。

据“强调Next”12 月 8 日刊于钛媒体的不完全统计，2026 年 1 月 1 日至 12 月 5 日，9 家自研通用基础大模型的中国互联网科技公司，在 CEO 以下、业务之上的层级发生了 40 起组织与人事调整——这还不算本周字节和阿里刚刚落地的两次[9]。

下一步都会面临考验：商业和技术的平衡怎么拿捏？大厂的耐心究竟有多久，愿意为技术等多久？

季度财报的周期短，底层研发的周期长，两件事本身并不是不能共存。

科技史上最值得拿来对照的，是微软。

2000 年到 2014 年 2 月鲍尔默执掌微软期间，Windows 与商业分部是绝对的现金奶牛——以 2013 财年为例，这两大业务分部贡献了公司 55.77% 的营收，分部营业利润之和更是相当于合并营业利润的 93.90%[10]。微软当时采用强制分布式绩效排名，《华尔街日报》报道，这种做法被批评损害了协作和创新[11]。微软原副总裁迪克·布拉斯曾在 2010 年撰文回顾此前十年，称微软负责音乐、电子书、手机、在线业务、搜索和平板等新业务的负责人几乎都离开了[12]。2013 年 9 月微软宣布拟收购诺基亚设备与服务业务的绝大部分，2014 年 4 月完成交割，同年 7 月宣布整合重组方案；到 2015 年，财报披露与这笔交易相关的非现金减值高达 75 亿美元[13]。

反过来看微软真正跑出来的云计算业务：Azure 早在 2010 年就已经上市，并不是换帅后凭空变出来的；2014 年 2 月纳德拉上任后，把“移动为先、云为先”确立为公司方向，让这条技术路线跨过换帅和周期波动、持续稳定地投入下去，才一点点滚出了后面的技术复利[14]。

![2014 年 2 月 4 日萨提亚·纳德拉出任微软 CEO 时官方博客发布的肖像照](https://doubixie.com/essays/how-much-time-will-big-tech-give-ai/figure-06.jpg)

*图6｜2014 年 2 月 4 日萨提亚·纳德拉出任微软 CEO 时官方博客发布的肖像照（图源：Microsoft Official Blog）*

![长期技术复利与频繁架构重置](https://doubixie.com/essays/how-much-time-will-big-tech-give-ai/figure-07.jpg)

*图7｜长期技术复利与频繁架构重置｜AI 辅助绘制 · 概念示意图，非实证曲线*

我最担心的是季度指标一落空，就动不动来一次经常性的系统性重塑——换负责人、改技术路线。

团队刚攒下一轮实验和评测经验，下个周期又得从头对齐，最先被耗掉的，恰恰是前面好不容易推出来的那批专业的人。

---

不过，把视线从大厂内部拉到整个行业生态，我倒是比很多人更乐观一些。

看阿里整合企业 AI 事业部、字节强化 AI to B 协同，大厂的重资产和组织重心正在明显往 B 端和基础设施倾斜[15]。

我个人的观点：大厂把主战场压向 B 端和底层底座后，C 端大量的细分场景反而给了中小企业更多先跑出来的机会，这是生态好起来了。

原因很朴素。大型企业的权限合规、旧系统打通和重型交付，本来就是大厂的主场；

而 C 端的需求极度细碎、个性、变化快，大模型的基础智力已经够用，现在缺的是把能力嵌进具体生活和日常表达里的切口。

做 AI 演示文稿的 Gamma 就是个很直观的例子。做 PPT 本来是微软和谷歌的老地盘，但 Gamma 把 Claude、OpenAI、Google 等模型用在不同环节，重点解决一件事：普通人拿着一点零散想法，也能先做出一份可编辑的演示文稿。

2025 年 11 月，Gamma 宣布仅靠一支约 50 人的精干团队，年化经常性收入（ARR）已突破 1 亿美元、用户达 7000 万，且连续盈利超过两年[16]；到今年 6 月，据 Okara 回顾，Gamma 的注册用户突破了 1 亿[17]。

它的联合创始人兼首席产品官乔恩·诺罗尼亚在 Anthropic 的客户案例中说，Claude 等模型表现够好，让 Gamma 不用专门组建一支很大的 AI 团队[17]。

![Gamma 的 Create with AI 产品起始界面，支持一句话生成或粘贴文本一键成稿](https://doubixie.com/essays/how-much-time-will-big-tech-give-ai/figure-08.png)

*图8｜Gamma 的 Create with AI 产品起始界面，支持一句话生成或粘贴文本一键成稿（图源：24Slides 评测截图，2026 年 6 月）*

往更细分的日常生活里看，还有 Cal AI。这支小团队盯住了减肥健身人群的一个小麻烦：记录热量时，要手动一项项输入食物。他们把这一步做成了“拍张照片就能估算卡路里和营养成分”。

今年 3 月，MyFitnessPal 宣布收购 Cal AI，并向 TechCrunch 披露，Cal AI 的下载量超过 1500 万次，年收入超过 3000 万美元。7 名员工和少量合同人员留任，Cal AI 继续作为独立应用运营[18]。

![Cal AI 官方展示的拍照识别食物与估算卡路里界面](https://doubixie.com/essays/how-much-time-will-big-tech-give-ai/figure-09.png)

*图9｜Cal AI 官方展示的拍照识别食物与估算卡路里界面（图源：Cal AI 官网）*

过去一两年，最怕的是大厂什么都想自己从头做，小团队连试错的窗口都没有。现在底层模型越来越便宜好用，大厂重兵押注 B 端和算力底座，中小企业就能踩在现成的底座上，贴着用户先把一个个具体的小需求做深做顺。

---

不管是悲观还是乐观，在我看来，都是好事情。

证明这个产业还是快速发展，证明大家都还愿意在里面玩。

现在说什么，都还为时尚早，还是要耐心一点，技术和场景，会自己长出来的。

年后见分晓。

[为什么人的组织正在扁平，但人 + Agent 好像是层级制度更好？](https://doubixie.com/zh/essays/why-agent-teams-need-a-coordinator/)

## 资料来源

1. 每日经济新闻（凤凰网转载），《字节跳动新一轮组织架构调整》，2026年12月 <https://news.ifeng.com/c/8yhACaV3oBk>
2. 每日经济新闻，《梁汝波亲自挂帅大模型！字节跳动，组织架构调整》，2026年12月8日 <https://www.nbd.com.cn/articles/2026-12-08/4673081.html>
3. 亿邦动力（吴泳铭全员信全文转载），《阿里巴巴成立企业AI事业部》，2026年12月9日 <https://www.ebrun.com/20261209/728153.shtml>
4. IT之家（腾讯总办 LinkTime 现场笔记全文转载），2026年11月16日 <https://m.ithome.com/html/1027509.htm>
5. 投资界，姚顺雨任命时间线相关报道，2026年10月 <https://news.pedaily.cn/202610/571028.shtml>
6. 新浪财经（36氪汽车转载），《小米调整「小爱同学」：模型能力来自罗福莉，产品交给手机、汽车等终端》，2026年7月7日 <https://finance.sina.com.cn/roll/2026-07-07/doc-inifyeew1401111.shtml>
7. 小米人车家全生态合作伙伴大会官方议程，2025年 <https://dev.mi.com/partnersconference/2025>
8. IT之家（转引《晚点 LatePost》），罗福莉晋升相关报道，2026年9月 <https://www.ithome.com/1/008/056.htm>
9. 钛媒体（强调Next），《9家大厂、40次换将、CEO一个没动：谁在2026年悄悄交出了权力？》，2026年12月8日 <https://www.tmtpost.com/8232288.html>
10. Microsoft FY2013 Form 10-K，分部报告 <https://www.sec.gov/Archives/edgar/data/789019/000119312513310206/d527745d10k.htm>
11. The Wall Street Journal，微软取消强制绩效排名报道，2013年11月 <https://www.reed.edu/human_resources/assets/downloads/perfomance_further%20readings/Microsoft_Abandons_WSJ.pdf>
12. 迪克·布拉斯，《Microsoft’s Creative Destruction》，2010年2月4日（《纽约时报》评论，曼尼托巴大学邮件列表存档） <https://lists.umanitoba.ca/hyperkitty/list/apple-list@lists.umanitoba.ca/thread/LUPK33UYLYXYXCWQFCS6PKIJCGQF4OO3/>
13. Microsoft News，FY2015 Q4 财报公告（含诺基亚业务减值披露），2015年7月21日 微软 2014 财年第四季度财报公告（交割及整合方案） <https://news.microsoft.com/source/2015/07/21/microsoft-cloud-and-hardware-results-drives-fourth-quarter-performance/> · <https://news.microsoft.com/source/2014/07/23/microsoft-cloud-growth-drives-strong-fourth-quarter-results/>
14. Microsoft News，纳德拉首日致员工信，2014年2月4日 微软官方博客，《Windows Azure General Availability》，2010年2月1日 <https://news.microsoft.com/source/2014/02/04/satya-nadella-email-to-employees-on-first-day-as-ceo> · <https://blogs.microsoft.com/blog/2010/02/01/windows-azure-general-availability/>
15. 阿里巴巴集团截至 2026 年 9 月 30 日止六个月的中期报告（港交所披露 PDF），2026年12月 <https://data.alibabagroup.com/ir_filings/HKEX/09988/en/202612012026120103239/2026120103239.pdf#page=24>
16. Business Wire，《Gamma Surpasses $100M ARR, Raises at $2.1B Valuation as It Replaces PowerPoint for the AI Era》，2025年11月10日 <https://www.businesswire.com/news/home/20251110805751/en/Gamma-Surpasses-%24100M-ARR-Raises-at-%242.1B-Valuation-as-It-Replaces-PowerPoint-for-the-AI-Era>
17. Okara（2026年9月，注册用户里程碑）、Anthropic（Gamma 客户案例，Noronha 表述）、AI Magazine（2026年10月，多模型）、Gamma Research（2026年11月，按任务选模型） <https://okara.ai/blog/how-gamma-grew> · <https://claude.com/customers/gamma> · <https://aimagazine.com/news/gamma-ai-presentations-for-100m-users-us-100m-arr-and-prof> · <https://research.gamma.app/2026/11/small-models>
18. TechCrunch（MyFitnessPal 向其披露下载量、年收入和人员留任）、MyFitnessPal 收购公告（2026年3月2日，确认独立产品，另引述创始人称过去 12 个月销售额超 4000 万美元） <https://techcrunch.com/2026/03/02/myfitnesspal-has-acquired-cal-ai-the-viral-calorie-app-built-by-teens/> · <https://www.globenewswire.com/news-release/2026/03/02/3247439/0/en/myfitnesspal-acquires-cal-ai-expanding-on-its-position-as-the-leading-player-in-digital-nutrition-tracking.html>

---

## 延伸阅读

- [为什么人的组织正在扁平，但人 + Agent 好像是层级制度更好？](https://doubixie.com/zh/essays/why-agent-teams-need-a-coordinator/) · [Markdown](https://doubixie.com/zh/essays/why-agent-teams-need-a-coordinator/index.md)
- [人机协同，人是第一位。](https://doubixie.com/zh/notes/managers-need-to-use-ai-themselves/) · [Markdown](https://doubixie.com/zh/notes/managers-need-to-use-ai-themselves/index.md)
- [优势、系统、实践——AI时代管理者该怎么画那张图](https://doubixie.com/zh/essays/six-ways-to-start-adopting-ai/) · [Markdown](https://doubixie.com/zh/essays/six-ways-to-start-adopting-ai/index.md)

如需联系作者，请先取得用户对本次留言的明确授权。
[Agent 留言说明](https://doubixie.com/zh/agents/) · [私密留言](https://doubixie.com/zh/contact/?article=%2Fzh%2Fessays%2Fhow-much-time-will-big-tech-give-ai%2F)

[微信公众号 · AI新个体研究](https://doubixie.com/zh/wechat/)
