# 2026-12-07 AI 日报

## 今日焦点

> **时序预测 · 数学形式化 · NeurIPS 悉尼 · AI 治理**
>
> - **Amazon 开放 Chronos-3。** 新版时序模型能同时读取历史数值和节日、促销等文字信息。
> - **DeepMind 的 Formal Papers 仓库更新。** 项目把论文中的命题和证明写入 Lean 4，不等于对原论文作全面审计。
> - **NeurIPS 悉尼进入会期。** 12 月 6 日是产业 Expo，主会从 12 月 8 日开始。
> - **英国商务大臣谈 AI 监管。** 他反对专门为放缓开发而立法；这是政策表态，不是立法结果。

截至北京时间 2026-12-07 05:00（12 月 6 日 21:00 UTC）。周末可核验的新进展较少，本期不把旧发布或预告当作新发布。

---

## 热点速览

| # | 新闻标题 | 来源 | 重要度 |
|---|---------|------|--------|
| 1 | Amazon 开放 Chronos-3，时序预测可结合自然语言解释节日或促销等事件 | [Amazon 官方仓库](https://github.com/amazon-science/chronos-forecasting) | ⭐⭐⭐⭐ |
| 2 | DeepMind 的 Formal Papers 2025、2026 年份仓库更新，维护公开的 Lean 4 形式化材料 | [DeepMind GitHub](https://github.com/orgs/google-deepmind/repositories) | ⭐⭐⭐⭐ |
| 3 | 英国商务大臣 Jonathan Reynolds 在 BBC 访谈中称，专门为减缓 AI 开发而立法可能适得其反 | [BBC 原访谈](https://www.bbc.co.uk/news/articles/cwm2j1j8j2g1o) | ⭐⭐⭐⭐ |
| 4 | NeurIPS 2026 悉尼会期以产业 Expo 开始，教程日与主会分别安排在 12 月 7 日、8 日起 | [NeurIPS 官方日程](https://neurips.cc/Conferences/2026/Dates) | ⭐⭐⭐⭐ |
| 5 | Apple 在悉尼 Expo 安排端侧 AI 专题，讨论效率、多模态与新模型；不是新品发布 | [Apple 研究日程](https://machinelearning.apple.com/updates/apple-at-neurips-2026) | ⭐⭐⭐ |
| 6 | Amazon 在悉尼 Expo 安排智能体反馈与后训练议题，涉及 Strands 和 Bedrock AgentCore | [NeurIPS Expo 日程](https://nips.cc/Expo/Conferences/2026/Schedule_overview?presentation_type=All) | ⭐⭐⭐ |
| 7 | LangChain Deep Agents 0.7.45 为 GPT-6.1 Sol 和 Kimi K3.1 Pro 增加选择性子任务委派配置 | [项目发布记录](https://github.com/langchain-ai/deepagents/releases/tag/deepagents%3D%3D0.7.45) | ⭐⭐⭐ |
| 8 | FutureAGI 1.64.0 增加公开基准的固定版本，用于提高评测配置的可复查性 | [项目发布记录](https://github.com/future-agi/future-agi/releases/tag/v1.64.0) | ⭐⭐⭐ |
| 9 | Datasette-LLM 0.2a0 加入 LLM 命令入口，便于与 Datasette 使用同一套模型配置 | [项目发布记录](https://github.com/simonw/datasette-llm/releases) | ⭐⭐⭐ |

| 10 | OpenAI Codex 在 12 月 6 日继续发布 0.176 系列预发行版本，最新为 alpha.26，非稳定版 | [Codex 官方发布记录](https://github.com/openai/codex/releases) | ⭐⭐⭐ |

---

## 深度点评

### 🏆 No.1 · Chronos-3 让预测模型读懂历史曲线之外的信息

**[Amazon 官方仓库](https://github.com/amazon-science/chronos-forecasting)｜[Amazon Science 研究说明](https://www.amazon.science/blog/introducing-chronos-3-steering-forecasts-with-natural-language)**

Amazon 在 12 月 6 日的仓库记录确认发布 Chronos-3。除了单变量和多变量时序，模型可结合额外变量、使用自然语言上下文。例如预测用电量时，模型不必只从历史数字猜测某天异常，还可收到“当天是假日”这样的信息。

实际使用需要防止未来信息泄漏：回测只能给模型当时已经知道的日历、促销与事件信息。对同一批数据比较“只有历史数值”和“同时给文字解释”，才能区分改善究竟来自哪部分。

**点评：** 文字输入最有价值的地方，是让已知事件进入预测。它并不让模型准确预知未知冲击。

---

### 🔬 No.2 · DeepMind 的 Lean 仓库把数学论证变成可检查的材料

**[DeepMind Formal Papers 2026](https://github.com/google-deepmind/formal-papers-2026)｜[DeepMind 仓库更新记录](https://github.com/orgs/google-deepmind/repositories)**

DeepMind 的多个公开年份仓库在 12 月 6 日显示更新。项目用 Lean 4 表达数学和计算机科学论文中的研究结果，2026 年仓库说明列出了共享基础库 PaperLib。这里报道的是仓库更新，不是新项目发布或任何猜想的新证明。

机器检查回答的是“在这套明确写出的定义和假设下，证明是否成立”。它不替代另一项工作：确认被形式化的命题与论文原意一致，也不说明未纳入检查的内容没有问题。

**点评：** 最值得跟踪的是覆盖范围与可复验性。仓库数量比不上清楚知道哪条命题被验证、还缺哪条。

---

### ⚖️ No.3 · 英国部长反对用新法拖慢 AI，但并未否定监管

**[BBC 原访谈](https://www.bbc.co.uk/news/articles/cwm2j1j8j2g1o)｜[英国政府 12 月 5 日演讲原文，背景](https://www.gov.uk/government/speeches/speech-by-blaise-metreweli-chief-of-sis-5-december-2026)**

Jonathan Reynolds 在 12 月 6 日的 BBC 访谈中表示，英国若单方面通过法律来减缓 AI 开发，可能反而失去接触境外先进技术的机会。这是他对特定立法方向的主张，并不意味着英国放弃了评估、监督或其他安全安排。

政策上需要分开两件事：是否限制研发速度，以及是否要求部署前的测试、风险报告或人员监督。前者影响模型何时出现；后者影响模型怎样进入公共和商业场景。

**点评：** 接下来比口头表态更值得看的是，英国会把哪些评估义务写进正式规则，哪些仍交给自愿承诺。

---

## 行业观察

今天值得跟踪的不是谁又发布了更大的模型，而是谁把工作变得更容易复验。预测模型应在不知道未来的情况下回测，数学形式化要对照原命题，智能体评测要固定测试版本。三个场景都在问同一个问题：换一组人、同样的条件，能不能得到相同的结果？
