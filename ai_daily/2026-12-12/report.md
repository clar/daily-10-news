# 2026-12-12 AI 日报

## 今日焦点

> **长任务模型 · 电网优化 · 硬件供应链 · AI 监管**
>
> - **GPT‑6.3 Astra 开始推出。** 新增原生音视频理解；Codex 与 Responses API 引入持续模式。
> - **DeepMind 发布电网仿真研究。** 模型能快速提出缓解拥堵的方案；没有实网节省数据。
> - **OpenAI 确认上海子公司的供应链用途。** 新消息是 12 月 11 日的回应，不是实体当天注册或服务开放。
> - **欧盟 AI 办公室收到两家公司答复。** 欧委会发言人确认评估中，未公布结论。

采编窗口：12 月 10 日 21:00 至 12 月 11 日 21:00 UTC。

## 热点速览

| # | 新闻标题 | 来源 | 重要度 |
|---|---|---|---|
| 1 | OpenAI 发布 GPT‑6.3 Astra，加入原生音视频理解，在 Codex 与 Responses API 引入持续模式 | [OpenAI](https://openai.com/index/introducing-gpt-6-3-astra/) | ⭐⭐⭐⭐ |
| 2 | Google DeepMind 公布两项电网拥堵研究，仿真求解可在毫秒级完成 | [DeepMind](https://deepmind.google/blog/canos-pst-and-canos-switch-easing-power-grid-congestion/) | ⭐⭐⭐⭐ |
| 3 | OpenAI 发言人确认上海子公司用于供应链运营，实体已经于 10 月注册 | [路透社：公司发言人](https://www.reuters.com/world/china/openai-sets-up-first-mainland-china-subsidiary-2026-12-11/) | ⭐⭐⭐⭐ |
| 4 | 欧委会发言人称已收到 OpenAI 与 Anthropic 的回复，AI 办公室正在评估 | [路透社：欧委会发言人](https://www.reuters.com/technology/anthropic-openai-filed-replies-eus-questions-commission-spokesperson-says-2026-12-11/) | ⭐⭐⭐⭐ |
| 5 | 部分 GPT‑5 系列和 o3 系列 API 的预定停用日期到来，不是当天才公布 | [OpenAI API 生命周期](https://developers.openai.com/api/docs/deprecations) | ⭐⭐⭐ |
| 6 | Hugging Face 发布 hf-s3ream，自测用 5 小时 40 分钟迁移 1,017 TiB | [Hugging Face](https://huggingface.co/blog/hf-s3ream) | ⭐⭐⭐ |
| 7 | DriveVerse 预印本用 Waymo 数据构建 90 个复杂交通仿真场景 | [arXiv](https://arxiv.org/abs/2612.17071) | ⭐⭐⭐ |
| 8 | Wipro 将营销与数字体验能力整合到 Designit，涵盖 AI 辅助营销运营 | [Wipro：NSE 公告](https://nsearchives.nseindia.in/corporate/Cslogin_11122026160034_PR.pdf) | ⭐⭐⭐ |
| 9 | ElevenLabs 披露 UniCredit 手机银行引入其 AI 助手；三倍是相对目标，不是同比 | [ElevenLabs](https://elevenlabs.io/blog/unicredit) | ⭐⭐⭐ |
| 10 | Anthropic 发布《Inside Anthropic》首集，公开研究及产品团队访谈 | [Anthropic](https://www.anthropic.com/podcast/welcome-to-anthropic) | ⭐⭐⭐ |

## 深度点评

### 🏆 No.1 · GPT‑6.3 Astra：长任务该按交付验收

[OpenAI 发布公告](https://openai.com/index/introducing-gpt-6-3-astra/)称，GPT‑6.3 Astra 开始向符合条件的 ChatGPT、Codex 和 API 用户推出，并支持原生音视频理解。API 每百万输入、缓存输入、输出 token 分别为 8、0.40、40 美元，与上一代 Astra 相同。单价相同，长任务总账单却不一定相同。

持续模式给模型更多时间试错。OpenAI 内部的一组数学研究题，在每题最多 24 小时下从常规最高推理强度的 67.3% 提升至 78.5%。这一结果不能直接套到生产任务。

**点评：** 衡量代码迁移或数据清理，该同时看通过验收的比例、单次交付总成本和人工返工，而不是谁能跑更久。

### ⚡ No.2 · 电网拥堵：机器学习能给调度员更多备选

[DeepMind](https://deepmind.google/blog/canos-pst-and-canos-switch-easing-power-grid-congestion/)的两项研究把机器学习与线路约束结合。一项仿真中 CANOS‑PST 让线路过载总量下降 31%，效果与所比优化器相当，求解速度快两个到三个数量级。这不是实际电网过载或电费下降 31%。

**点评：** 较快求解的现实价值是值班员能及时比较、复核更多方案。遇到异常是否保守，以及如何退回传统调度，比一次仿真的峰值更影响落地。

### 🏭 No.3 · 上海供应链实体不是服务上线

据[路透社采访的公司发言人](https://www.reuters.com/world/china/openai-sets-up-first-mainland-china-subsidiary-2026-12-11/)，上海子公司用于支持供应链，实体于 10 月 12 日登记；12 月 11 日的增量是公司公开确认用途。

**点评：** 工业设计与电子产品等登记范围，不能证明产品已量产，也不能推出 ChatGPT 在中国大陆开放。应等产品和地区的分别公告。

### 🗃️ No.4 · 数据迁移：别把一次基准当价目表

[Hugging Face](https://huggingface.co/blog/hf-s3ream)把从 AWS S3 到自家存储桶的复制分给多个云任务，内部测试迁移 1,017 TiB、约 1,170 万个文件，用了 5 小时 40 分钟。所称低于每 TiB 1 美元是这一次的 Jobs 成本，不含源端流量、请求或目的端存储等全部费用。

**点评：** 能搬完还不等于能交接。大规模迁移除了整体耗时，还要验证内容完整性和失败后能否从断点继续。

## 行业观察

AI 走入长任务和电网后，关键是把验收交给可以独立核对的证据：代码测试、电网约束和数据校验各不相同，但都比单一跑分更接近实际部署。
