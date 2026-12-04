# 2026-12-05 AI 日报

## 今日焦点

> **开放权重 · 日本算力 · 公共部门应用 · AI 治理**
>
> - **阿里开放 Qwen4-35B-A3B。** Qwen4 系列首款开放权重模型支持文本、图片和视频输入，原生上下文上限为 100 万 token。
> - **AirTrunk 计划在日本新增约 900 MW 的 IT 容量。** 新开发项目预计投资约 200 亿美元，不是已投产容量。
> - **英国发布《邓弗里斯宫 AI 原则》。** 这是一份自愿治理框架，不是法律。
> - **OpenAI 与加州达成全州协议。** 面向州及地方政府工作人员开放工具采购和使用渠道，不代表所有机构已部署。

截至北京时间 2026-12-05 05:00（12 月 4 日 21:00 UTC）。

---

## 热点速览

| # | 新闻标题 | 来源 | 重要度 |
|---|---------|------|--------|
| 1 | 阿里发布 Qwen4-35B-A3B 开放权重，同步提供 Qwen Cloud API | [Qwen 官方仓库](https://github.com/QwenLM/Qwen4) | ⭐⭐⭐⭐ |
| 2 | AirTrunk 拟投入约 200 亿美元开发日本新数据中心，计划新增约 900 MW IT 容量 | [AirTrunk](https://airtrunk.com/airtrunk-plans-us20b-for-new-developments-in-japan-under-its-us30b-roadmap/) | ⭐⭐⭐⭐ |
| 3 | 纳斯达克宣布 Anthropic 将于 12 月 21 日开盘前纳入纳斯达克 100 指数 | [Nasdaq](https://www.nasdaq.com/press-release/anthropic-pbc-join-nasdaq-100-indexr-inclusion-coincide-annual-december) | ⭐⭐⭐⭐ |
| 4 | Ditchley 基金会发布《邓弗里斯宫 AI 原则》，提出以人为本的开发和应用框架 | [Ditchley](https://www.ditchley.com/news/ditchley-launches-the-dumfries-house-principles-on-ai) | ⭐⭐⭐⭐ |
| 5 | OpenAI 与加州签署全州协议，向州与地方政府工作人员扩大 AI 工具可用范围 | [OpenAI](https://openai.com/index/expanding-ai-access-california-government/) | ⭐⭐⭐ |
| 6 | F5 签约收购智能体安全与治理公司 Zenity，交易仍待交割 | [SEC 披露](https://www.sec.gov/Archives/edgar/data/1048695/000104869526000080/ffiv-20261203.htm) | ⭐⭐⭐ |
| 7 | Multiverse Computing 发布 Ash 两款边缘机器人模型，参数比对应原版减少约六成 | [发布方技术说明](https://huggingface.co/blog/MultiverseComputingCAI/ash-a-compact-robot-model) | ⭐⭐⭐ |
| 8 | OECD 发布经济展望，将 AI 相关投资列为经济增长动力之一，同时提醒关注市场重新定价风险 | [OECD](https://www.oecd.org/en/about/news/press-releases/2026/12/oecd-economic-outlook-growth-holds-but-buffers-are-wearing-thin.html) | ⭐⭐⭐ |
| 9 | MiniMax 公开 Forge V2.0 技术报告，介绍 M4 的大规模强化学习后训练基础设施 | [MiniMax 技术报告](https://huggingface.co/blog/MiniMaxAI/forge-v2) | ⭐⭐⭐ |
| 10 | AWS 发布企业用量追踪指南，区分 Quick 和 Kiro 的工具采用情况与用量 | [AWS](https://aws.amazon.com/blogs/machine-learning/monitor-aws-quick-and-kiro-usage-and-adoption-across-your-organization/) | ⭐⭐⭐ |

---

## 深度点评

### 🏆 No.1 · Qwen4 的 100 万上下文，放到了可自托管的模型里

**[Qwen 官方模型卡](https://huggingface.co/Qwen/Qwen4-35B-A3B)｜[Qwen 官方发布记录](https://github.com/QwenLM/Qwen4)**

阿里开放 Qwen4-35B-A3B 的权重，许可证为 Apache 2.0。模型采用混合专家架构，每个 token 激活约 30 亿参数，支持文本、图像和视频输入，原生上下文上限为 100 万 token。官方也同步提供云端 API。

激活参数少不等于只需加载 30 亿参数；其余权重、上下文缓存与多模态输入都有成本。团队在比较本地与云端时，更该试项目真实用到的上下文长度，分别记录首包时间、显存和完整任务成功率。

**点评：** 长上下文的价值不在于能塞进多少内容，而在于塞进去以后，模型能不能稳定找到并使用关键证据。

---

### 🏗️ No.2 · AirTrunk 的日本扩张，要看电力和分期交付

**[AirTrunk 投资公告](https://airtrunk.com/airtrunk-plans-us20b-for-new-developments-in-japan-under-its-us30b-roadmap/)**

AirTrunk 公布新开发计划，拟在日本投入约 200 亿美元，新增约 900 MW 的 IT 容量。这是新项目计划，不是已经支付的资本开支，也不是现有服务器能使用的电力。公司把它列在一份约 300 亿美元的日本投资路线图内。

AI 与普通云服务都会争用数据中心资源。比起总金额，分期交付、接入电网时间和客户承诺更能判断计划何时转化为有效容量。IT 容量也不是加速卡数量，不能直接换算出训练或推理能力。

**点评：** 路线图说明资金愿意往哪里投；只有电力接入、机房移交和设备到位，才会真正改变算力供给。

---

### ⚖️ No.3 · 英国 AI 原则落地前，先区分共识和义务

**[Ditchley 基金会发布说明](https://www.ditchley.com/news/ditchley-launches-the-dumfries-house-principles-on-ai)**

Ditchley 基金会在白金汉宫公布《邓弗里斯宫 AI 原则》。框架由行业、研究界及公共部门参与讨论，倡导围绕人的利益开发和应用 AI。它不是英国成文法，也不自动产生监管处罚或报告义务。

自愿框架的意义在于协调参与方，并提供一套可以比较的承诺。后续应看各方是否明确责任人、可衡量目标和披露节奏，以及哪些做法会进入采购条款、行业标准或正式规则。

**点评：** 原则让方向更清晰；是否有效，要看参与者愿不愿意公开做到什么、哪里没做到。

---

### 🏛️ No.4 · 加州扩大政府 AI 工具可用范围，部署成效仍待验证

**[OpenAI 合作公告](https://openai.com/index/expanding-ai-access-california-government/)**

OpenAI 公布与加州达成全州协议，使州及地方政府工作人员可以获得其 AI 工具。官方列举的潜在用途包括文件整理、预算管理和行政工作，但并未由此确认所有部门已经开通，或公众服务已经提速。

适合优先试的是可复核、可逆的行政事项，例如草拟和分类；涉及福利资格、执法或其他可能影响居民权利的决定，则需要清楚的人类责任与复核途径。衡量效果也应同时看返工率和办理时间，而不只看激活人数。

**点评：** 全州协议解决“能不能用”，并不解决“在哪些流程可以放心用”。两者之间需要可审计的试点。

---

## 行业观察

开放权重让更多团队可以把模型放到自己的硬件上，政府合作和智能体治理则提醒人们：**把模型放到业务里，不等于完成部署。** 对基础设施看实际交付，对政府工具看复核和服务成效，对机器人压缩看真实设备上的稳定性。三类进展，都不宜只拿公告数字衡量。
