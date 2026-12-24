# AI 日报 · 2026-12-25

## 今日焦点

> **模型权重开放 · 多模态创作 · 算力管制与投资 · 具身智能供应链**
>
> - **GLM-5.4** 开放权重；智谱首次旗舰循环 Transformer 的公开部署和许可成为关注点。
> - **OpenAI** 在 ChatGPT Work 和 Codex 推出音频生成，Altman 同时提出加强联邦层面的 AI 监管。
> - **SK 海力士** 计划 2027 年通过基金投资 100 亿美元于 AI 与半导体；美国先进 AI 芯片出口限制立法有新进展。
> - **瑞萨与 Atom** 签署人形机器人芯片合作备忘录，目标包括在半导体工厂验证真实应用。

---

## 热点速览

| # | 新闻标题 | 来源 | 重要度 |
|---|---------|------|--------|
| 1 | **美国总统表示将签署加强对华先进 AI 芯片出口限制的法案；尚非签署完成** | [Reuters](https://www.reuters.com/world/trump-sign-chip-export-controls-into-law-soon-nbc-news-reports-2026-12-24/) | ⭐⭐⭐⭐⭐ |
| 2 | **SK 海力士披露 2027 年拟通过管理型基金投向 AI 和半导体，规模 100 亿美元** | [Reuters](https://www.reuters.com/technology/sk-hynix-says-it-will-invest-10-billion-ai-semiconductors-2026-12-23/) | ⭐⭐⭐⭐ |
| 3 | **GLM-5.4 开放权重（23 日发布，24 日报道其许可更新）；采用循环 Transformer** | [智谱模型卡](https://huggingface.co/zai-org/GLM-5.4) · [报道](https://timesof.ai/2026/12/zai-releases-glm-5-4-open-weights-loop-transformer) | ⭐⭐⭐⭐ |
| 4 | **ChatGPT Work 与 Codex 新增音频生成和分层编辑能力，向付费用户逐步开放**（24 日开发者社区公告） | [OpenAI](https://help.openai.com/en/articles/6825453-chatgpt-release-notes) | ⭐⭐⭐⭐ |
| 5 | **Altman 呼吁设联邦 AI 监管机构，讨论前沿模型能力和安全边界** | [AP](https://apnews.com/article/3d10f19c663c16ac63dac554bcf4830f) | ⭐⭐⭐⭐ |
| 6 | **瑞萨与东京人形机器人创业公司 Atom 签署共同研发芯片及工厂应用合作备忘录** | [瑞萨公告](https://www.renesas.com/ja/about/newsroom/atom-renesas-collaboration) | ⭐⭐⭐⭐ |
| 7 | **纽约州州长签署大型数据中心监管立法，并达成修订方案** | [WRVO](https://www.wrvo.org/2026-12-24/ny-gov-hochul-cuts-deal-to-sign-data-center-moratorium-bill) · [Spectrum News](https://spectrumlocalnews.com/nys/buffalo/news/2026/12/24/hochul-signs-new-data-center-protections-into-law-in-new-york) | ⭐⭐⭐⭐ |
| 8 | **据报道，三星与 LG 加强数据中心冷却市场布局，美国运营商寻求更多供应商** | [DIGITIMES](https://www.digitimes.com/news/a20261223VL218/samsung-cooling-data-center-lg-lg-electronics.html) | ⭐⭐⭐ |
| 9 | **Meta 和卡内基梅隆大学的 Memor 6B 空间智能模型迎来公开研究关注**（23 日预印本，24 日报道） | [论文](https://arxiv.org/abs/2612.38632) · [项目](https://github.com/facebookresearch/memor) | ⭐⭐⭐⭐ |
| 10 | **研究补读：Nature 论文分析约 550 万篇科学论文中的虚构引文风险**（23 日发表） | [Nature](https://www.nature.com/articles/s41586-026-11457-9) | ⭐⭐⭐⭐ |
| 11 | **任务管理应用 Things 支持 MCP 公开测试，可与 AI 助手连接**（22 日公告，24 日报道） | [公司支持页](https://culturedcode.com/things/support/articles/8842121/) · [TechCrunch](https://techcrunch.com/2026/12/24/popular-to-do-app-things-now-works-with-chatgpt-and-claude/) | ⭐⭐⭐ |

---

## 深度点评

### 🏆 No.1 · 先进芯片出口限制立法进一步明朗

**[Reuters](https://www.reuters.com/world/trump-sign-chip-export-controls-into-law-soon-nbc-news-reports-2026-12-24/)**

12 月 24 日，美国总统表示将签署限制先进 AI 芯片对华出口的法案。路透报道，法案此前已在国会两院一致通过，而这次表态较之前的不确定性更为明确。中国方面发出反制警告。

当前的新闻是签署意向，不宜直接等同于法律已经生效；具体实施条件还要看正式法律文本及监管安排。对 AI 行业来说，出口政策不仅关系到训练设备可用性，也影响芯片供应商和数据中心的长期规划。

下一步值得观察的是正式签署与实施节奏，以及不同市场的算力供给、成本和新项目交付变化。

**点评：** AI 算力的可获得性正在成为跨国模型开发与商业化的重要变量。

---

### 🚀 No.2 · GLM-5.4 权重开放，参数之外的推理效率实验

**[智谱模型卡](https://huggingface.co/zai-org/GLM-5.4) · [官方架构介绍](https://z.ai/blog/glm-5.4) · [24 日报道](https://timesof.ai/2026/12/zai-releases-glm-5-4-open-weights-loop-transformer)**

GLM-5.4 早在 11 月已有产品发布；这次的新进展是模型权重的开放以及相应的部署生态，并非新的旗舰版本。约 7540 亿参数的模型使用循环架构，在相同参数存储规模下通过重复计算增加推理深度。

厂商认为该架构可以达到更大参数模型的部分能力，但这一结论仍需要独立复核。更深的计算也可能增加每个 token 的推理耗时，因此应综合测量端到端响应时间、实际任务成本与完成率，而非只看参数数量。

权重可下载不意味着使用条件无限制：模型仓库标记为自定义许可，尤其是第三方模型服务商应核验现行商业使用条款。

**点评：** 循环结构是否有实际优势，要看单位任务成本与可靠性，而非单一算力或参数指标。

---

### 🥉 No.3 · AI 创作工具开始把声音纳入多模态生产流程

**[OpenAI 更新日志](https://help.openai.com/en/articles/6825453-chatgpt-release-notes) · [开发者社区公告](https://community.openai.com/t/sound-generation-in-chatgpt-and-codex/1447015)**

OpenAI 更新日志将音频生成列为 12 月 23 日新功能，开发者社区 24 日发布公告。ChatGPT Work 和 Codex 可以按文本描述为项目生成音效、环境音、器乐和语音，并组合音轨。官方称在网页和桌面端向付费计划逐步开放，现阶段不提供 API。

创作软件的典型工作流需要画面、音效与叙述同步，因此只有更逼真的声音还不够；可靠控制时序、响应修改与输出试听同样关键。

对于视频、互动演示和游戏原型制作，集成式音频工具可能降低跨工具协调成本，但是否可用仍取决于具体账户的发布进度，并需关注素材版权与音频授权。

**点评：** 多模态产品竞争正在从单个素材的生成质量，转向不同媒体之间的协调与编辑体验。

---

### 🏅 No.4 · SK 海力士从存储芯片业务拓展行业投资

**[Reuters](https://www.reuters.com/technology/sk-hynix-says-it-will-invest-10-billion-ai-semiconductors-2026-12-23/) · [WSJ](https://www.wsj.com/tech/ai/sk-hynix-to-begin-next-year-with-10-billion-ai-bet-41ec24cd)**

SK 海力士在 24 日公布的监管文件中披露，2027 年计划向聚焦 AI 和半导体机会的基金投入 100 亿美元，预计按季度以现金出资。尚未公布具体投资对象。

在 AI 数据中心带动存储需求的背景下，零部件厂商正在积累资本，并探索核心业务以外的投资回报。但基金出资不是新建晶圆产能，也不等于已经增加高带宽内存交付量。

下一步应观察实际基金配置、资本回收与既有存储业务之间的平衡。

**点评：** 半导体企业的角色正在向生态投资者延伸，但投资承诺仍需与产品供给分开评估。

---

### 🏅 No.5 · 日本机器人供应链开始寻找真实工厂中的应用验证

**[瑞萨公告](https://www.renesas.com/ja/about/newsroom/atom-renesas-collaboration)**

瑞萨电子与 Atom 宣布合作，围绕机器人专用半导体的需求和适配，并探索在瑞萨半导体制造设施内的试用。两家公司提出关注性能、能效和可靠性。

Atom 成立于 2025 年 11 月。瑞萨则拥有广泛的嵌入式和功率半导体产品线；合作给机器人设计方和芯片企业提供了共同了解实际工业需求的机会。

目前还属于备忘录及试验规划阶段，没有公布量产订单或已经达到经济效益的证据。真正决定商业普及的将是实际任务的可靠运行、维护成本与工人安全。

**点评：** 机器人领域的价值链不仅是模型和整机，真实生产环境的验证与长期可靠性同样构成竞争门槛。

---

## 行业观察

圣诞假期前的消息显示，AI 企业从模型发布环节逐渐扩展到多模态工具、数据中心能源成本、半导体基金和工业部署。与此同时，监管讨论从模型安全延伸到算力供应以及地方社区能源负担。研究上，开放模型与空间智能仍在推进，但许可限制、独立验证和可持续成本将决定技术能否转化为稳定工作流。本文以北京时间 12 月 25 日清晨为采编时点，较早发表而首次纳入的研究或产品消息已标注日期。
