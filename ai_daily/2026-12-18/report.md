# AI 日报 · 2026-12-18

## 今日焦点

> Mistral 5 首批开放权重预览，Meta 推出可编辑视频模型，OpenAI 披露选举信息来源的使用量。厂商性能与用量数字均不等于独立审计。

## 热点速览

| # | 新闻标题 | 来源 | 重要度 |
|---|---|---|---|
| 1 | Mistral 发布 5 Nano、Flash 开放权重预览 | [Mistral](https://mistral.ai/news/mistral-5/) | ⭐⭐⭐⭐⭐ |
| 2 | Meta 发布 Muse Video 2 和 Muse Image 2（12 月 16 日发布，17 日更新） | [Meta](https://about.fb.com/news/2026/12/introducing-muse-image-2-muse-video-2-new-ai-features/) | ⭐⭐⭐⭐ |
| 3 | OpenAI 披露 2026 年选举问答所用权威数据 | [OpenAI](https://openai.com/index/global-post-election-report/) | ⭐⭐⭐⭐ |
| 4 | NVIDIA 报告 RTX 工作站上 FLUX 扩散推理对比 PyTorch eager 最高加速 3.30 倍 | [NVIDIA](https://developer.nvidia.com/blog/cut-diffusion-model-latency-on-rtx-gpus-with-torch-tensorrt-rtx/) | ⭐⭐⭐⭐ |
| 5 | NVIDIA 将于 1 月退役 AI Workbench，桌面应用及 CLI 下载计划 1 月 8 日下线 | [NVIDIA](https://forums.developer.nvidia.com/t/ai-workbench-discontinued-on-january-15-2027/392676) | ⭐⭐⭐ |
| 6 | Google 公布 Gemini Titanium，仅面向经额外审查的防御合作伙伴（12 月 16 日） | [Google](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/) | ⭐⭐⭐ |
| 7 | LangChain 推出完整代理轨迹评估模型 raven-1（12 月 16 日） | [LangChain](https://www.langchain.com/blog/raven-1-evaluating-agent-trajectories) | ⭐⭐⭐⭐ |
| 8 | Adobe 在 Photoshop 和 Lightroom 加入生成式 AI 开关（12 月 16 日） | [Adobe](https://blog.adobe.com/en/publish/2026/12/16/expanding-choice-control-transparency-over-generative-ai-across-creative-cloud) | ⭐⭐⭐ |
| 9 | Anthropic、HHMI Janelia 与 Arm 扩展面向物理设备的 MHS 规范，仍是研究预览（12 月 16 日） | [Anthropic](https://www.anthropic.com/news/model-hardware-standard-arm) | ⭐⭐⭐ |
| 10 | 德国电信实时电话翻译 12 月 15 日上线，OpenAI 次日发布集成案例 | [OpenAI](https://openai.com/business/customer-stories/deutsche-telekom-iaw/) | ⭐⭐⭐ |

## 深度点评

### 🏆 No.1 · Mistral 5 的激活参数较少，但总参数仍影响部署

[Mistral 发布说明](https://mistral.ai/news/mistral-5/)列出 Nano 为 950 亿总参数、70 亿激活参数，Flash 为 4,220 亿总参数、240 亿激活参数。厂商称 Nano 能在单张 NVIDIA Hopper GPU 上运行，但这不是对所有 Hopper 型号、数值精度和上下文长度的保证。活跃参数较少有助于控制每个 token 的计算；部署仍要算总权重、量化和上下文缓存。实际成本应按同一任务和延迟目标下的吞吐量比较。

### 🎬 No.2 · 视频生成进入局部修改阶段

[Meta](https://about.fb.com/news/2026/12/introducing-muse-image-2-muse-video-2-new-ai-features/)称 Muse Video 2 单段最长 30 秒，支持同步音频、延展和按关键帧局部修改。更长内容依赖多段衔接，并非一次生成不限时长。[Adobe](https://blog.adobe.com/en/publish/2026/12/16/expanding-choice-control-transparency-over-generative-ai-across-creative-cloud)则给 Photoshop 和 Lightroom 增加可逆的生成式 AI 开关。生产流程更关心的是改一处能否保住其余镜头，以及在交付不允许使用生成式 AI 时能否明确关掉它。

### 📐 No.3 · 代理质量不能只看最后一句话

[LangChain](https://www.langchain.com/blog/raven-1-evaluating-agent-trajectories)的 raven-1 分析一次运行中的消息和工具调用，并让判断指向具体证据。最终答案正确并不保证中间没有重复动作。部署方可用同一批真实失败案例对比漏报率及人工复核耗时，避免把厂商基准当作通用结果。

## 行业观察

- [OpenAI 选举复盘](https://openai.com/index/global-post-election-report/)称，超过 2,000 万条流程相关问题使用 Democracy Works 核验信息；选举日附近约 1,500 万条问答使用美联社实时计票。数字是公司报告的问答量，不是独立用户数或准确率审计。关键仍是能追溯选区、更新时间和来源。
- NVIDIA 的加速数字是特定模型与硬件的峰值；有固定工作流的团队，应按自己的首图时间、批量吞吐与画质比较，不宜套用峰值。
