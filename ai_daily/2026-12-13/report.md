# 2026-12-13 AI 日报

## 今日焦点

> **数学证明待复核 · 开放模型权重 · 联邦防御治理 · 指数换仓**
>
> - OpenAI 数学仓库新增 12 份手稿，并更新 Lean 形式化材料；公开不等于独立验证完成。
> - Thinking Machines Lab 开放 Inkling 2 Mini Base，是后训练前的基础检查点，不是重发对话助手。
> - 美国白宫要求跨部门工作组在 30 天内拟定联邦网络防御措施。
> - 纳斯达克公布年度换仓完整名单；新确认包括 CoreWeave 调出，变更 12 月 21 日开盘前生效。

采编窗口：12 月 11 日 21:00 至 12 月 12 日 21:00 UTC（北京时间 12 月 13 日 05:00 截止）。跨日补记单独标注。

## 热点速览

| # | 新闻标题 | 来源 | 重要度 |
|---|---|---|---|
| 1 | OpenAI 数学仓库新增 12 份手稿，涉及 abc、Schanuel 与扩展黎曼假设；结论待独立复核 | [OpenAI 数学仓库](https://github.com/openai/math/commit/2c4c41bc) | ⭐⭐⭐⭐ |
| 2 | Thinking Machines Lab 开放 Inkling 2 Mini Base：264 亿总参数的预训练多模态检查点 | [Thinking Machines Lab](https://thinkingmachines.ai/news/inkling-2-mini-base/) | ⭐⭐⭐⭐ |
| 3 | 美国白宫发布 NSPM-19，要求联邦机构拟定事件报告和防御协作改进措施 | [白宫备忘录](https://www.whitehouse.gov/presidential-actions/2026/12/national-security-presidential-memorandum-nspm-19/) | ⭐⭐⭐⭐ |
| 4 | 纳斯达克公布年度五进五出完整名单，Anthropic 加入此前已预告 CoreWeave 调出获确认 | [纳斯达克公告](https://ir.nasdaq.com/news-releases/news-release-details/nasdaq-announces-annual-reconstitution-nasdaq-100-indexr) | ⭐⭐⭐⭐ |
| 5 | 密码学研究人员公开呼吁向合格研究人员提供受控的前沿模型访问，不代表平台已改规则 | [研究人员公开信](https://cryptography-letter.ai/) | ⭐⭐⭐ |
| 6 | Qwen Code v0.29.10 发布，托管会话创建时固定项目与用户指令，也显示子会话等待状态 | [Qwen Code 发布说明](https://github.com/QwenLM/qwen-code/releases/tag/v0.29.10) | ⭐⭐⭐ |
| 7 | 跨日补记：Cloudflare 在 Workers AI 发布 Clef 2，单次支持最多 32 张图，托管价格与前代相同 | [Cloudflare 发布说明](https://developers.cloudflare.com/changelog/post/2026-12-11-clef-2-workers-ai/) | ⭐⭐⭐ |
| 8 | 宇树 RobotSkills 仓库更新，列出绘画、棋类和整理等项目，六项 R1-D 家务技能仍待端到端真机验证 | [宇树官方仓库](https://github.com/unitreerobotics/unitree_robotskills) | ⭐⭐⭐ |
| 9 | OpenAI Node SDK v7.74.0 增加代理会话到期支持，并暴露重试等待时间和调用摘要 | [Node SDK 发布说明](https://github.com/openai/openai-node/releases/tag/v7.74.0) | ⭐⭐⭐ |
| 10 | FINAL-Bench 发起固定预算挑战，让参与者设计训练策略教 1,024 个数字神经元组成的合成电路完成判断 | [作者公告](https://huggingface.co/blog/FINAL-Bench/the-brain-teaching-challenge-how-would-you-teach-1) | ⭐⭐⭐ |

## 深度点评

### 🏆 No.1 · 数学手稿公布，审查重点是命题到底说了什么

[OpenAI 数学仓库提交](https://github.com/openai/math/commit/2c4c41bc) · [仓库说明](https://github.com/openai/math/blob/main/README.md)

新提交包含 12 份手稿，涉及 abc 猜想、Schanuel 猜想和 Dedekind ζ 函数的扩展黎曼假设等。OpenAI 将这些材料归为未命名内部模型的成果，不能归给近日上线的 GPT-6.3 Astra。仓库也提到 Levent Alpöge 团队 12 月 7 日对重叠问题的声明；这次提交不解决成果优先权问题。

Lean 让审查更容易，但仍须分别核对形式化声明与原题是否一致、检查器能否在公开环境通过、定义和假设是否恰当。公布候选证明与数学界确认是两件事。

### 🧪 No.2 · 底模权重给后训练实验留下同一条起跑线

[发布公告](https://thinkingmachines.ai/news/inkling-2-mini-base/) · [模型卡](https://thinkingmachines.ai/model-card/inkling-2-mini-base/)

开放的是 Inkling 2 Mini 助手背后的预训练权重，总参数 264 亿，支持图文输入、文本输出。它没经历面向助手行为的后训练，不能把成品的指令遵循表现直接套过来。

同一底模配不同训练数据、反馈和评测，能更清楚地观察某种行为究竟来自后训练还是原始权重。值得看后续对照实验是否同时披露成本和失败样例。

### 🧭 No.3 · 联邦网络防御先改信息流和响应机制

[白宫安全备忘录 NSPM-19](https://www.whitehouse.gov/presidential-actions/2026/12/national-security-presidential-memorandum-nspm-19/)

备忘录要求部门在 30 天内拟定改进措施，涉及联邦网络事件报告、关键基础设施运营者的信息交流，以及跨部门响应预案。这是给联邦行政体系的工作指令，不等于私企从当天起就有一套新义务。

后续要以正式方案的覆盖对象、报告门槛和保密规则为准。能不能发现风险是一件事，消息能不能及时到达有权采取防御措施的人是另一件事。

### 📊 No.4 · Anthropic 纳入与 CoreWeave 调出不是同一项新消息

[年度调整完整公告](https://ir.nasdaq.com/news-releases/news-release-details/nasdaq-announces-annual-reconstitution-nasdaq-100-indexr) · [12 月 3 日预告](https://www.nasdaq.com/press-release/anthropic-pbc-join-nasdaq-100-indexr-inclusion-coincide-annual-december)

纳斯达克公布五进五出，12 月 21 日开盘前生效。Anthropic 按快速纳入规则加入此前已公布，此次新增信息是完整名单。模型公司入选和算力租赁公司调出不构成一对一替换，也不能用指数调整代替对两家公司业务的判断。

看影响要分清首次预告、名单公布和实际生效三个时点。

## 行业观察

开放模型、证明和评测让外部更容易复查，但不会自动验证结论。先问公布的是结果还是验证材料、外部现在能复查到哪一步。
