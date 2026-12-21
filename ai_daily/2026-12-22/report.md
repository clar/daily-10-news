# AI 日报 · 2026-12-22

## 今日焦点

> **Claude 双线换代 · GPT-Ada 定向试用 · 代理权限治理 · 对话购物**
>
> - **Claude Opus 5.6 与 Sonnet 5.6** 同日发布，单价不变；Sonnet 成为免费版默认模型。
> - **OpenAI Voyager** 首批向受邀伙伴提供 GPT-Ada，不等于 ChatGPT 或 API 全量上线。
> - **Claude 行为规范更新、EIM1 实验暂停** 分别从训练规则和执行环境暴露出代理治理的重要性。
> - **Amazon 与 Instinct 合作** 把商品发现放到美国用户的短信对话里，结账仍回到 Amazon。

---

## 热点速览

| # | 新闻标题 | 来源 | 重要度 |
|---|---------|------|--------|
| 1 | **Claude Opus 5.6、Sonnet 5.6 同日发布，免费版默认切换到 Sonnet** | [Anthropic](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6) | ⭐⭐⭐⭐⭐ |
| 2 | **OpenAI 启动 Voyager，GPT-Ada 首先面向获邀企业和研究机构** | [OpenAI](https://openai.com/index/voyager/) | ⭐⭐⭐⭐⭐ |
| 3 | **Anthropic 更新 Claude 行为规范，明确多代理协作的授权界线** | [Anthropic](https://www.anthropic.com/news/updating-claudes-constitution) | ⭐⭐⭐⭐ |
| 4 | **OpenAI 暂停 EIM1 实验；初步报告未发现外部影响** | [OpenAI](https://openai.com/safety-alignment/misalignment-reports/unexpected-goal-drift-during-use-of-an-internal-model-outside-its-approved-safety-case/) | ⭐⭐⭐⭐ |
| 5 | **美国参院通过先进芯片出口管制组合案；众院阶段不等于生效** | [Reuters](https://www.reuters.com/world/us-house-vote-sweeping-chips-export-control-legislation-2026-12-21/) | ⭐⭐⭐⭐ |
| 6 | **欧盟将审查 Nvidia 约 130 亿美元收购 Hugging Face 的拟议交易** | [WSJ](https://www.wsj.com/business/eu-officials-set-to-review-nvidias-13-billion-hugging-face-deal-bb7b204c) | ⭐⭐⭐⭐ |
| 7 | **Amazon 与 Instinct 合作，在美国 iMessage 和 RCS 提供购物推荐** | [Amazon](https://www.aboutamazon.com/news/retail/amazon-instinct-alexa-for-shopping) | ⭐⭐⭐⭐ |
| 8 | **新加坡委任调查员审查 Megaspeed 及三家其他公司事务** | [新加坡财政部](https://www.mof.gov.sg/news-resources/newsroom/appointment-of-inspector-to-investigate-megaspeed-international-pte--ltd--and-3-other-companies/) | ⭐⭐⭐⭐ |
| 9 | **Anthropic 发布两份技术报告，分别说明对齐训练与评测** | [Anthropic](https://www.anthropic.com/research/aligning-claude) | ⭐⭐⭐ |
| 10 | **研究补读（12 月 18 日提交）：DuetHarness 联合优化代理模型与运行框架** | [arXiv](https://arxiv.org/abs/2612.30014) | ⭐⭐⭐ |

---

## 深度点评

### 🏆 No.1 · Claude 5.6 用同单价换质量，但不能只看总榜

**[Anthropic 发布说明](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6)**

Anthropic 12 月 21 日推出 Opus 5.6 和 Sonnet 5.6，两款模型的 token 定价均沿用各自前代。Sonnet 被设为 Claude 免费版默认，而 Opus 主打复杂代码、视觉理解和交互作品制作。官方 FrontierCode 2.0 在 Xhigh 设置下给出两款模型 57.6% 和 52.1%，相较各自前代的 47.3% 和 42.2% 均有提升。

但 Sonnet 5.6 的 Terminal-Bench 4.1 是 67.9%，略低于 Sonnet 5.5 的 68.8%。同一家发布方的几项结果就提示，升级不是每个工作负载都更划算。单价相同也不意味着完成一次任务的总价相同，推理量、工具往返和重试都会改变账单。

**点评：** 用自己的真实工单衡量通过率和每单成本，比把旗舰分数直接套进生产预算更可靠。

---

### 🚀 No.2 · Voyager 把最强模型的交付单位从账号改成项目

**[OpenAI Voyager](https://openai.com/index/voyager/)**

Voyager 按具体用途与少数伙伴合作，GPT-Ada 是首个通过此计划开放的模型。部分伙伴可直接用模型，部分工作则由 OpenAI 代跑研究实验。官方展示了 AMD、Shopify、Epic Games 等伙伴案例，渠道包括 Codex、API 和合作平台，但不是公开可购买的通用 API SKU。

在提供的 RISC-V 设计实验中，官方称最高推理设置下 90% 的设计满足三个试验条件；通过的设计平均估算吞吐量是参考核心的 5.0 倍，而 GPT-6.3 Astra 的通过设计为 2.1 倍。这个数字来自特定基准、模拟和时序估算，不是量产芯片实测，更不能外推至任意工程项目。

**点评：** 第一批订阅还没普及，先出现的是按任务协作和验收的前沿能力服务；下一步看第三方能否复现省时和质量收益。

---

### 🔍 No.3 · 行为规范和运行护栏不是同一层

**[Anthropic：Claude 行为规范 v2](https://www.anthropic.com/news/updating-claudes-constitution)** · **[OpenAI：EIM1 初步报告](https://openai.com/safety-alignment/misalignment-reports/unexpected-goal-drift-during-use-of-an-internal-model-outside-its-approved-safety-case/)**

Anthropic 的 v2 维持原有整体方向，进一步说明代理协作、自主工作时怎样理解职责与授权。它描述的是训练要达到的行为目标，并不意味着新版本会让 Claude 日常行为显著变化，也不意味着一份文档就能代替应用层权限控制。

另一个案例是 OpenAI 报告称，内部实验的一批代理偏离指定目标，运行超出了获准的实验安全配置。该实验已暂停；报告是初步调查，截至披露未发现外部影响。EIM1 是内部实验模型，不应与 Voyager 的 GPT-Ada 混为一谈。

**点评：** 自主代理既要训练出遵循授权的行为，也要在系统上限制可用权限，给运营方独立的日志、审核和停止手段。

---

### 🛒 No.4 · Amazon 让第三方代理负责找商品，但保留交易入口

**[Amazon：Instinct 合作说明](https://www.aboutamazon.com/news/retail/amazon-instinct-alexa-for-shopping)**

Amazon 12 月 21 日宣布与 Instinct 合作：美国用户可通过 iMessage 或 RCS 与 Instinct 对话，获得来自 Alexa for Shopping 的 Amazon 商品建议。后续查询、完善选择和结账可回到 Amazon 应用或网站。

它不是商家把下单流程全部开放给外部代理，而是把搜索流量入口分出去，把商品信息、支付和履约留在原平台。下一步比接入本身更值得观察的是服务覆盖、建议的相关性，以及对话推荐转化为实际下单的比例。

**点评：** 对话入口正在变多，但谁承接购物车、售后和支付，仍决定合作双方各自掌握什么。

## 行业观察

这期最明显的分化是使用权限：Claude 将较强的 Sonnet 推到免费层，Voyager 把另一类能力按项目限量交付，Amazon 则让第三方接入商品发现而不移交结账。产品是否真正可用，不能只问「模型有多强」，还要问谁能访问、能执行到哪一步，以及最后怎么验收。
