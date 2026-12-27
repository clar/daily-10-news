# AI 日报 · 2026-12-28

## 今日焦点

> **高带宽内存量产 · 工业具身智能 · 欧洲模型自主性 · 多模型路由 · 科研可信度**
>
> - **SK 海力士** 27 日宣布提前量产 8 层 32GB HBM4E；其披露的单引脚速度超过 16Gbps、能效较 HBM4 提升逾 20%。
> - **工业机器人** 优必选累计下线 5,000 台，生产与实际长期使用仍是不同指标；智元另预告 29 日发布 NORA。
> - **欧洲 AI** 《金融时报》27 日报道欧洲 EUROPA 开放前沿模型项目正利用公共超级计算设施推进训练，初版仍待发布。
> - **模型工程** OpenMOSS 更新 27B 具身模型权重，Vercel 则推出自动模型路由公开测试。
>
> 本期截至北京时间 12 月 28 日 05:04 左右。圣诞周末新消息较少；25–26 日未覆盖的新进展及早前研究单独注明日期，不作为 27 日首发。

---

## 热点速览

| # | 新闻标题 | 来源 | 重要度 |
|---|---------|------|--------|
| 1 | **SK 海力士 HBM4E 提前量产**（27 日，8 层 32GB，单引脚速率逾 16Gbps） | [公司新闻中心](https://news.skhynix.com/cn/mass-production-hbm4e/) | ⭐⭐⭐⭐⭐ |
| 2 | **欧盟继续推进自主前沿模型 EUROPA**（27 日报道；Domyn 联合体利用欧洲公共超级计算基础设施，初版未发布） | [FT](https://www.ft.com/content/66f35b8f-34dd-437b-bbd6-c31f81150dd5) · [Domyn 11 月进展](https://www.domyn.com/news/domyn-demonstrates-trillion-parameter-scale-on-european-supercomputer) | ⭐⭐⭐⭐ |
| 3 | **优必选累计下线工业人形机器人逾 5,000 台**（26 日活动、27 日后续报道；涵盖多机型） | [证券时报](https://www.stcn.com/article/detail/4397156.html) · [上海证券报](https://finance.eastmoney.com/a/202612273965177420.html) | ⭐⭐⭐⭐ |
| 4 | **OpenMOSS 公布 ETA-RL-27B 具身智能模型权重**（26 日更新，Apache 2.0；强化学习版本） | [模型卡](https://huggingface.co/OpenMOSS-Team/ETA-RL-27B) | ⭐⭐⭐⭐ |
| 5 | **Vercel AI Gateway 自动路由进入公开测试**（26 日公告，根据任务选择模型、记录实际路由结果） | [Vercel 更新日志](https://vercel.com/changelog/auto-routing-now-available-on-ai-gateway) | ⭐⭐⭐ |
| 6 | **DeepSeek Harness 发布 0.4.0 首个候选版本**（26 日发布、27 日后续关注；会话与模型配置等改进） | [GitHub 发布页](https://github.com/deepseek-ai/deepseek-harness/releases) | ⭐⭐⭐ |
| 7 | **智元 NORA 拟于 29 日发布**（27 日发布预告，硬件参数、定价、量产时间尚未揭晓） | [第一财经](https://www.yicai.com/brief/103508503.html) · [IT之家](https://www.ithome.com/1/048/237.htm) | ⭐⭐⭐ |
| 8 | **OpenRouter 提供 Kimi K3.2 Flash 接入**（25 日上线，27 日跟进；约 100 万词元上下文） | [OpenRouter](https://openrouter.ai/provider/moonshotai) · [RuntimeWire](https://runtimewire.com/article/kimi-k3-2-flash-gets-self-serve-api-access-through-openrouter) | ⭐⭐⭐ |
| 9 | **日本建筑 AI 公司 H2Corporation 获 23 亿日元 A 轮融资**（25 日公告、26 日行业媒体报道；用于日美澳扩展） | [公司公告](https://prtimes.com/main/html/rd/p/000000005.000148057.html) · [建材时报](https://kenzai-times.com/articles/h2corporation-aisp-mitsumori-ai-2026-12/) | ⭐⭐⭐ |
| 10 | **怀柔科学数据技能银行推进科研落地**（27 日应用报道，平台原始发布为 7 月） | [新京报](https://www.bjnews.com.cn/detail/1798326556019972.html) · [中科院原始公告](https://cnic.cas.cn/tzgg/202607/t20260731_8258183.html) | ⭐⭐⭐ |
| 11 | **Nature 研究估算 2025 年科研论文含 128,193 条虚构引文**（23 日发表，本周补读；四个学术数据库，非全球普查） | [Nature](https://www.nature.com/articles/s41586-026-11457-9) · [康奈尔大学](https://news.cornell.edu/stories/2026/12/ai-sometimes-gives-credit-where-its-not-due-research-citations) | ⭐⭐⭐⭐ |

---

## 深度点评

### 🏆 No.1 · SK 海力士提前量产 HBM4E，内存供应继续向系统级效率竞争

**[SK 海力士 27 日公告](https://news.skhynix.com/en/mass-production-hbm4e/)**

公司已完成下一代高带宽内存 HBM4E 的开发并宣布启动量产，首批量产规格为 8 层 32GB。公司称相比 HBM4，新产品的每引脚速度超过 16Gbps、能效提升超过 20%。6 月曾交付 12 层 48GB 样品；此次提前推进的是不同规格，不能将两者视为相同量产进度。

HBM 不仅影响模型参数能在计算单元附近存放多少，也影响实际推理中数据搬运开销。在 AI 加速器规格、芯片间通信与模型压缩等条件不断变化时，容量、带宽、功耗和良率需要一起衡量。8 层优先量产反映公司对客户需求的判断，而不只是盲目追求堆叠层数。

公司说明生产级产品还将用于客户资格验证，并随实际需求扩大产量。公告尚未公布全面客户出货规模；应观察认证、良率和系统交付，而不是直接把量产宣布等同于确定订单或收入。

**点评：** 观察 AI 算力产业链时，内存的可交付性与系统优化越来越重要，单一算力峰值并不能代表最终成本。

---

### 🚀 No.2 · 机器人产业从模型能力和样机，转向量产、交付与使用验证

**[证券时报](https://www.stcn.com/article/detail/4397156.html) · [上海证券报](https://finance.eastmoney.com/a/202612273965177420.html) · [OpenMOSS 官方模型卡](https://huggingface.co/OpenMOSS-Team/ETA-RL-27B)**

优必选 26 日称工业人形机器人累计下线数量超过 5,000 台，覆盖 Walker S 及 Cruzr 等系列；相比去年同期累计第 1,000 台，工厂生产规模有明显提升。另一方面，OpenMOSS 团队新发布约 270 亿参数的多模态具身智能模型强化学习权重，模型卡提供多个仿真基准的评估结果。

两项进展分别代表硬件规模与模型研究的进步，但可靠性、维护成本、真实任务成功率和连续作业效率不能从生产数量或仿真成绩直接推算。人形机器人在已有工业设备可执行的任务上，仍须证明其灵活性能够抵消新增成本。

智元 27 日预告其面向文娱互动的 NORA 将于 29 日首发，提醒市场具身智能并非只有工厂场景。不同形态的产品必须分别验证商业可行性，不能把演出展示和稳定工业作业按同一标准衡量。

**点评：** 2027 年值得追踪的不是机器人简单跑了多少次演示，而是同类任务能否以可预测的成本长时间重复执行，以及客户是否会持续扩容。

---

### 🔑 No.3 · 欧洲开放模型计划，考验公共算力与长期产业融资

**[金融时报 27 日报道](https://www.ft.com/content/66f35b8f-34dd-437b-bbd6-c31f81150dd5) · [Domyn 11 月 12 日公告](https://www.domyn.com/news/domyn-demonstrates-trillion-parameter-scale-on-european-supercomputer)**

欧洲 EUROPA 项目由 Domyn 牵头，计划构建开放的前沿模型，覆盖欧洲不同的语言和产业需求。Domyn 在 11 月披露利用德国 JUPITER 超算验证万亿参数规模训练能力；FT 27 日报道该项目继续推进，初版预计在接下来数月内面世。

公共超级计算资源能减轻部分硬件资金压力，但从训练系统验证到形成能长期维护、反复迭代的模型，仍涉及训练数据、工程人才、推理集群及持续融资。一个项目在计算规模上可行，并不意味着已经达到最领先模型的实际性能。

欧洲能否构建自主模型和本地应用的互补关系，取决于模型能否真正服务本地企业，以及独立评估、授权范围和推理服务是否符合其不同语言市场的需求。

**点评：** 与其仅比较数据中心投资金额，不如在模型公开后观察多语言能力、工业任务适配和可持续服务成本。

---

### 🧭 No.4 · 从自动路由到科研引文：AI 基础设施需要保留检查与追溯

**[Vercel](https://vercel.com/changelog/auto-routing-now-available-on-ai-gateway) · [Nature 原文](https://www.nature.com/articles/s41586-026-11457-9) · [新京报](https://www.bjnews.com.cn/detail/1798326556019972.html)**

26 日 Vercel 宣布自动模型路由公开测试，可按请求选择模型、考虑缓存并记录路由决策。此类平台试图降低企业自己维护模型选择规则的成本，但实际效果仍须看相同任务的准确率、延迟、成本和实际选择记录。

23 日发表的 Nature 研究估计，四个学术数据库在 2025 年出现约 12.8 万条虚构引文，研究者发现传统论文审核流程未能剔除其中所有错误。该研究说明生成看似合理的引文和找到可核实文献并不是一件事；它也不是对所有论文或所有 AI 辅助写作者的定量判断。

27 日新京报介绍怀柔科学数据技能银行的实际推进。其原始平台在 7 月已经发布，将数据来源、访问条件、适用场景等组织成可供智能体识别的描述。更丰富的结构化来源信息有望降低数据误用，但仍需要科研人员核对原始资料和推导过程。

**点评：** 模型选择、信息来源和执行结果都应能够回溯；让工作流自动运行并不等于免除检查。

---

## 行业观察

年末的新增消息既涉及 AI 基础设施扩容，又涉及工业机器人生产、模型路由和科研工作流。单一榜单或演示很难反映系统的交付质量。下一步应观察可量产硬件、可复现基准、稳定商业服务和可信的数据来源能否共同转化为真正可持续的应用。
