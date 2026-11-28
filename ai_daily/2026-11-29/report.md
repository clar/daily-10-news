# AI 日报 · 2026-11-29

> 截至北京时间 11 月 29 日 05:00（11 月 28 日 21:00 UTC）。日期能确认、但首发时刻不详的动态，不写成精确的 24 小时内首发。

## 今日焦点

> **机器人验收 · 模型专用化 · AI 权力制衡 · 日本本地部署**
>
> - **Robots’ Last Exam** 把奶茶制作、收银等工作流程搬进仿真环境，重点看最终任务是否完成。
> - **Liquid AI d1.3-ultra** 在独立评测的决策指数上达到约 76 分；这个分数衡量的是专门的决策任务，不是通用推理。
> - **Vitalik 讨论前沿 AI 治理** 认为不能把安全寄托在一家「好公司」抢先，提出由不同司法辖区的独立机构共同控制的设想。
> - **Sakana AI 更新 Sawara 路线** 首个较小模型目标仍是 2027 年初，面向本地部署等需求，尚未发布。

---

## 热点速览

| # | 新闻标题 | 来源 | 重要度 |
|---|---------|------|--------|
| 1 | Robots’ Last Exam 向公众开放，首批覆盖 10 个仿真工作场景；机器人约束模式在首轮试验中没有模型完成整套任务 | [项目官网](https://robots-last-exam.com/)、[机器之心](https://m.sohu.com/a/1107477293_122014422) | ⭐⭐⭐⭐ |
| 2 | Liquid AI d1.3-ultra 获独立决策模型评测约 76 分，评测成本为每百万任务 133 美元 | [Artificial Analysis](https://artificialanalysis.ai/decision-models/d1-3-ultra) | ⭐⭐⭐⭐ |
| 3 | Sakana AI 创始人称 Sawara 小模型目标为 2027 年初，后续再做较大版本 | [创始人专访](https://techcrunch.com/2026/11/28/sakana-ais-ceo-says-its-homegrown-models-are-about-more-than-japans-national-security/)、[Sakana AI](https://sakana.ai/symposium-2026/) | ⭐⭐⭐⭐ |
| 4 | Vitalik 发文反驳「让更审慎的公司抢先」的 AI 安全思路，强调跨辖区合作与外部制衡 | [Vitalik 原文](https://vitalik.eth.link/general/2026/11/28/contra_scott_on_sura.html) | ⭐⭐⭐ |
| 5 | Qwen Code v0.29.0 发布，托管任务在服务故障转移后可验证检查点并继续运行 | [GitHub 发布说明](https://github.com/QwenLM/qwen-code/releases/tag/v0.29.0) | ⭐⭐⭐ |
| 6 | Kiro Enterprise 开始分批预览 GPT 6 Luna，上下文为 100 万词元，推理仅在美国地域运行（11 月 27 日公告，未标时刻） | [Kiro 更新日志](https://kiro.dev/changelog/models/gpt-6-luna-for-enterprise/) | ⭐⭐⭐ |
| 7 | DeepSeek API 文档说明工具可按需加载，以保留既有提示缓存；不是所有型号和接口都支持（11 月 28 日见报道，能力并非首次出现） | [DeepSeek API 文档](https://api-docs.deepseek.com/guides/tool_calls/)、[报道](https://www.gate.com/news/detail/deepseek-rolls-out-deferred-tool-loading-for-api-25922804) | ⭐⭐⭐ |
| 8 | Pinky 更新 iPhone 屏幕识别边界，特定情况下不再在弹窗或通知覆盖时读取受屏蔽应用 | [GitHub 发布说明](https://github.com/DIYgod/pinky/releases/tag/v2026.1128.3) | ⭐⭐⭐ |
| 9 | Teriks 上传 Kandinsky 5.0 Lite 十秒文生视频模型的社区量化权重，并非原厂新模型 | [Hugging Face 提交记录](https://huggingface.co/Teriks/Kandinsky-5.0-T2V-Lite-distilled16steps-10s-quants/commits/main) | ⭐⭐⭐ |
| 10 | Kimi for Science 开放首批申请，单项目最高 2 万美元 API 额度，12 月 8 日截止（11 月 27 日公开，首发时刻未标明） | [Kimi 项目页](https://www.kimi.ai/news/kimi-for-science-program) | ⭐⭐⭐ |

---

## 深度点评

### 🏆 No.1 · 具身智能考的是交付，不是单步动作

**[Robots’ Last Exam 项目页](https://robots-last-exam.com/) · [首轮试验报道](https://m.sohu.com/a/1107477293_122014422)**

新基准复刻了 10 种工作场所。第一轮试验从其中抽取 16 条完整流程，例如做饮品或收银。研究人员只给工作目标，不给逐步指令，最后检查成品和流程结果。

在约束较少的 Agent Mode 下，Claude Fable 5.2 完成 5 条流程；换成受仿真双臂机器人约束的模式，9 个受测模型都没完成整条流程。这是仿真试验，不是实体机器人的现场部署成绩，也不意味着模型一个动作都不会做。

接下来值得看的是团队是否公布足够细的失败分类，以及同一任务能否由其他团队复现。一次失败究竟源自规划、感知、控制还是仿真接口，会决定下一步需要改模型还是改系统。

**点评：** 演示里抓到杯子不等于交付一杯咖啡。采购机器人时，完整工作流成功率比单动作成绩更有参考价值。

---

### 🚀 No.2 · Liquid AI 给决策模型算了一笔任务账

**[Artificial Analysis 评测页](https://artificialanalysis.ai/decision-models/d1-3-ultra)**

Artificial Analysis 给 Liquid AI 的 d1.3-ultra 约 76 分，记录的成本为每百万评测任务 133 美元。评测页列出 66K 上下文和文本、图像输入支持。

这类模型面向分类、排序和结构化字段判断，不一定需要输出长篇解释。对发票处理或工单分流，能力接近时，流水线每完成一项工作的价格比标称词元价格更有意义。

榜单成本只适用于它自己的测试组合。企业更应在真实样本上量误判、拒判与人工补审的比例，尤其是错误会继续传到下一个系统的流程。

**点评：** 最便宜的模型未必是最便宜的流程。把返工和人工复核一起计价，才能知道这类专用模型值不值。

---

### 🌏 No.3 · Sakana AI 把日本本地部署写进模型路线

**[TechCrunch 对创始人 David Ha 的专访](https://techcrunch.com/2026/11/28/sakana-ais-ceo-says-its-homegrown-models-are-about-more-than-japans-national-security/) · [Sakana AI 既有路线说明](https://sakana.ai/symposium-2026/)**

Sakana AI 此前已介绍从预训练做起的 Sawara。11 月 28 日刊发的专访补充了管理层的目标：较小版本瞄准 2027 年初，之后再推出较大版本，并将本地部署作为小版本的用途之一。

自研基模不等于完全替代海外模型。Sakana 已有编排外部模型的 Fugu，以及在既有开放权重上适配日语的 Namazu。自研方案让对数据、模型定制和部署方式有更严要求的客户多一个选择。

这次是路线信息，不是交付。下一步要看本地部署许可、硬件需求，以及与现有方案相比，Sawara 在日本产业任务上能否跑得更好或更便宜。

**点评：** 能否在客户自己的环境中上线，比是不是「本国模型」更能决定这条路线的商业价值。

---

### 🧭 No.4 · Vitalik 把 AI 治理问题落到谁能停机

**[Vitalik：《Contra Scott on SURA》](https://vitalik.eth.link/general/2026/11/28/contra_scott_on_sura.html)**

Vitalik 回应 Scott Alexander 对 SURA（单方面停止工作、提高公众意识）的批评。他认为，个人退出前沿研发可以是合理选择，但不能替代更广泛的协调，也不宜指望一家自认为更审慎的公司赢得竞赛就能解决安全问题。

文章提出一个讨论用方案：让独立治理的机构分设在不同司法辖区，任何一方都不能单独取得完整模型权重，并可以独立暂停系统。作者把它明确当作供讨论的设想，不是已有部署或监管决定。

判断这类机制，要看关键权力是否真的分离、约束能否由外部验证，以及无人履行责任时谁可以介入。否则换了股权或托管结构，实际控制权可能没变。

**点评：** 一项治理机制是否有效，要看参与方意见不合时它还能不能发挥作用，而不是只看启动时有多少人签字。

---

## 行业观察

今天的几则动态都把竞争从「模型有多强」推进到「系统如何交付」。仿真机器人要交出成品，决策模型要把错判和返工算进成本，托管智能体要在服务中断后接着工作。实际采用者更该要求两组数字：完整工作流的成功率，以及失败时恢复、复核和接管的代价。
