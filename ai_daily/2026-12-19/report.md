# AI 日报 · 2026-12-19

## 今日焦点

> 实时 AI 开始同时处理语音、视频和后台任务。OpenAI 更新 GPT-Live，Meta 开放 Muse 语音 API；Google 的 Gemini Helium 则把重点放在高频任务成本。

## 热点速览

| # | 新闻标题 | 来源 | 重要度 |
|---|---|---|---|
| 1 | OpenAI 发布 GPT-Live-1.2，实时语音对话可接收视频输入 | [OpenAI API 更新日志](https://developers.openai.com/api/docs/changelog) | ⭐⭐⭐⭐⭐ |
| 2 | Gemini Helium 面向高用量、多步骤任务，在 Gemini API 和 AI Studio 提供 | [Google](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/) | ⭐⭐⭐⭐⭐ |
| 3 | Meta 开放 Muse Realtime Voice，前台语音和后台任务可并行 | [Meta](https://research.meta.ai/blog/muse-realtime-voice) | ⭐⭐⭐⭐ |
| 4 | Microsoft 宣布加快抗量子和混合密码迁移，尚非完成迁移 | [Microsoft](https://www.microsoft.com/en-us/security/blog/2026/12/18/accelerating-the-transition-to-stronger-cryptography/) | ⭐⭐⭐⭐ |
| 5 | Locai 发布 58.7 GB Nemotron 压缩权重，编码自测变化小、闭卷知识降幅较大 | [模型卡](https://huggingface.co/locailabs/Locai-Nemotron-3.5-59GB) | ⭐⭐⭐ |
| 6 | 腾讯混元发布 Hy Image3.5，更新文生图及图像编辑（12 月 17 日） | [腾讯](https://hy.tencent.com/research/hy-image35) | ⭐⭐⭐ |
| 7 | 上海发布 2026–2028 年“人工智能＋消费”行动方案 | [上海市商务委](https://sww.sh.gov.cn/zwgkgfqtzcwj/20261217/87bd1e921e224c639f039798561f9627.html) | ⭐⭐⭐ |
| 8 | Google.org 公布九家获研究经费、算力或模型资源支持的机构（12 月 17 日） | [Google.org](https://blog.google/company-news/outreach-and-initiatives/google-org/research-activation-fund/) | ⭐⭐⭐ |
| 9 | Amazon FAR 发布仓储扫码分拣机器人实验（12 月 16 日） | [Amazon FAR](https://far.amazon/blog/far-1-manipulation/) | ⭐⭐⭐ |
| 10 | OpenAI 随 GPT-Live-1.2 发布语音安全评估 | [OpenAI 系统卡](https://deploymentsafety.openai.com/gpt-live-1-2/preparedness-framework) | ⭐⭐⭐ |

## 深度点评

### 🏆 实时对话有两种延迟要解决

[OpenAI](https://developers.openai.com/api/docs/changelog)的实时视频输入减少描述画面的时间；[Meta](https://research.meta.ai/blog/muse-realtime-voice)的异步设计减少工具任务卡住对话的时间。实际使用可分别测试打断、画面变化后更新的速度，以及后台结果如何接回当前话题。

### 🚀 Helium 应按完成任务的成本比较

[Google 的评测](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/)称默认推理设置下输出 token 少逾四成而匹配 Hydrogen 的最高智能分数；在内部编码测试中，中等推理配置估算成本节省 20%–30%。结果依赖任务和设置，不能把 token 降幅直接等同于账单降幅。

### 🧪 压缩模型不能只看一个代码分数

[Locai 模型卡](https://huggingface.co/locailabs/Locai-Nemotron-3.5-59GB)在同为 NVFP4 的厂商对照中，权重从 75.0 GB 降到 58.7 GB，SWE-bench Verified 从 70.1 降到 68.9，闭卷 SimpleQA-Verified 从 21.6% 降到 4.1%。有可靠检索的编码助手和离线闭卷问答，不宜用同一种方式评价压缩效果。

## 行业观察

- [Amazon FAR](https://far.amazon/blog/far-1-manipulation/)的仓储基准包含抓取、找码、扫描和归位。真实部署应看整条作业链，而非单个动作的成功率。
- 上海方案和 Microsoft 迁移声明是计划，而非已完成的产品或部署；系统卡也应与独立实测分开看。
