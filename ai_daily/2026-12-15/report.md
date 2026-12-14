# 2026-12-15 AI 日报

## 今日焦点

> **主动代理 · 开放权重 · 平台准入 · 算力项目落地**
>
> - **Google 推出 Gemini Agent。** 首批向美国、加拿大、澳大利亚和韩国符合条件的个人用户免费推出；可并行跟进事项并主动提醒。
> - **DeepSeek 更新 V4.1 Flash。** 1214 版上线网页、应用和 API，并发布模型权重；厂商把长任务的完成时间列为重点。
> - **OpenAI 发布 Skydive。** 在获准的 Mac 桌面上用语音或文字实时操作应用，用户可当场接管。
> - **英国 CMA 要求 WhatsApp 暂时维持竞争对手的接入。** 这是调查期间的临时措施，不是认定 Meta 违规。
> - **算力项目呈现不同推进阶段。** 英伟达对印度 LTN Compute 入股；AWS 在新加坡签的是新增容量备忘录；ChronoScale 则宣布已有一批 GPU 开始产生收入。

采编截至北京时间 12 月 15 日 05:00（12 月 14 日 21:00 UTC）。日期以原始公告或论文为准；企业性能与部署说法按其披露归属。

## 热点速览

| # | 新闻标题 | 来源 | 重要度 |
|---|---|---|---|
| 1 | Google 推出 Gemini Agent：将主动简报、多任务跟进和授权后的 Gmail、Calendar 接入放入同一对话；首批覆盖四个市场 | [Gemini 发布记录](https://gemini.google/au/release-notes/?hl=en-AU) | ⭐⭐⭐⭐⭐ |
| 2 | DeepSeek V4.1-Flash-1214 上线网页、应用和 API，调用方式不变；同步开放权重，主攻长任务与并行工具调用 | [DeepSeek 发布公告](https://api-docs.deepseek.com/news/news261214/) · [模型卡](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214) | ⭐⭐⭐⭐⭐ |
| 3 | OpenAI 发布 Skydive：在获得屏幕及控制权限后实时操作 Mac 应用，支持语音和文字指令；向部分地区 Pro 与全球 Business Premium 逐步推出 | [OpenAI 产品公告](https://openai.com/index/meet-skydive/) | ⭐⭐⭐⭐ |
| 4 | 英国 CMA 对 Meta 施加临时措施，要求 WhatsApp 维持竞争对手代理在调查启动前的接入条款 | [CMA 决定与案件进度](https://www.gov.uk/cma-cases/suspected-abuse-of-a-dominant-position-by-meta-in-relation-to-its-treatment-of-third-party-ai-assistants-and-agents-on-its-whatsapp-platform-in-the-uk) | ⭐⭐⭐⭐ |
| 5 | 英伟达约投入 21.9 亿印度卢比（约 2400 万美元）入股印度 LTN Compute；L&T 披露签约及股份配发 | [L&T 交易所公告](https://investors.larsentoubro.com/News.aspx) · [金额核对](https://www.reuters.com/world/india/nvidia-invests-219-bln-rupees-indias-lt-unit-ltn-compute-2026-12-14/) | ⭐⭐⭐⭐ |
| 6 | AWS 与新加坡经济发展局就拟新增 100 MW 数据中心容量签署备忘录，分配条款仍待敲定 | [AWS 公告](https://press.aboutamazon.com/aws/2026/12/aws-and-edb-sign-memorandum-of-understanding-on-proposed-100mw-of-new-data-centre-capacity-in-singapore) | ⭐⭐⭐⭐ |
| 7 | 腾讯云在迪拜 GITEX 披露面向中东的 AI 产品组合及与 OmniOps、myco、JOCOM、A47 Media 的四项合作 | [腾讯云公告](https://www.prnewswire.com/ae/news-releases/tencent-cloud-deepens-middle-east-ecosystem-with-expanded-enterprise-ai-portfolio-and-regional-partnerships-302966458.html) | ⭐⭐⭐ |
| 8 | ChronoScale 披露与 STN 在得州 Odessa 园区部署的首批 4,000 块 GPU 已开始贡献收入，未披露该批收入金额 | [SEC 披露附件](https://www.sec.gov/Archives/edgar/data/1549084/000149315226056608/ex99-1.htm) | ⭐⭐⭐ |
| 9 | 《Nature Machine Intelligence》发表紧凑型粒子加速器优化研究，将生成模型与人类偏好反馈结合 | [论文原文](https://www.nature.com/articles/s42256-026-01341-6) | ⭐⭐⭐ |
| 10 | OpenAI 公布 CodeRabbit 设计师用 Codex 将设计推进到生产代码的案例；是单一团队的工作流案例，不是生产率对照试验 | [OpenAI 客户案例](https://openai.com/business/customer-stories/coderabbit-design-production-codex/) | ⭐⭐⭐ |
| 11 | 《npj Entomology》发表沙漠蝗虫监测观点文章，建议将机器学习、地面机器人和人工核验纳入现有监测流程，尚非大规模部署结果 | [文章原文](https://www.nature.com/articles/s44434-026-00012-2) | ⭐⭐⭐ |

## 深度点评

### No.1 · Gemini Agent 争的是常用入口，不只是单次问答

Google 的新品把待办和对话放在一起：任务可并行推进，用户可以继续追问或调整；邮件和日历需先连接。Google 称代理行动前会向用户确认。美国还提供联系本地商家和 Google Pay 结账能力，不能将这两项视为首批四国一律可用。

同日更新的 Gemini Live 也能把口头交代的任务留在后台继续处理，适用市场和平台不同。真正的新体验是用户不用为了一个正在跑的任务留在原界面。观察这类产品，除了看是否能一直跑，还应看权限能否撤回、任务能否停下，以及执行前和执行后的记录是否容易找到。

### No.2 · DeepSeek 把长任务墙钟时间摆上台面

1214 是 V4.1 Flash 的更新，不是新的旗舰系列。官方称它用并行工具调用减少等待，在 DeepSWE v1.1 和 Terminal-Bench 4.1 上改善性能与实际耗时之间的取舍；这些是厂商公布的测试，不等同于任意工具架构下的速度收益。

对接入方而言，最有用的复测是在相同权限、工具与通过标准下，比较端到端耗时、完成率和返工次数。并行能缩短独立操作的等待，但对先查再决定的串行步骤帮助有限。API 调用方式不变，也不代表现有工作流可以跳过回归检查。

### No.3 · Skydive 把交互从后台任务拉回屏幕

Skydive 与 Gemini 的后台任务是两种体验：在 Skydive 会话中，模型看的是经授权的桌面实时画面，用户可以看到点击过程、边说边纠正，也可随时停止。OpenAI 的速度比较针对特定电脑操作测试，并非所有任务一律快同样的倍数。试用这类工具时，应把实时屏幕访问、哪些操作需要确认、以及谁能及时接管分开看。

### No.4 · WhatsApp 案说明平台接入是代理竞争的一部分

CMA 12 月 9 日启动调查，14 日用了临时措施，要求竞争代理按调查启动前的条款继续运营。争议不只是模型是否好用，也在于第三方能否在用户已经每天打开的通信应用里触达他们。

这不意味着 WhatsApp 必须永久向所有新代理开放，也不是对 Meta 的最终违法认定。后续值得看的是条款、接入对象与正式调查结论，而不是把恢复原有接入直接理解为开放一个通用平台。

### No.5 · 数据中心公告要按阶段读

今天三条新闻对应三种不同证据：英伟达对 LTN Compute 的股权投资是一笔资本动作；AWS 与新加坡的 100 MW 是拟分配容量，条款尚待敲定；ChronoScale 公告的 4,000 块 GPU 是已开始产生收入的一批设备，但没有披露收入金额。把它们都计作同等的“AI 算力新增”会混淆融资、供电和商业运营三个阶段。

## 行业观察

代理竞争正在分成几条线：模型团队压缩长任务的实际等待，消费产品把任务接进用户常用的邮件和通信入口，监管机构则审视这些入口由谁控制。同样的证据标准也适用于算力：签了备忘录、机器通电、客户验收和开始计费，不是同一个里程碑。
