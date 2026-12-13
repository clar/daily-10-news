# 2026-12-14 AI 日报

## 今日焦点

> **编程代理决策接口 · 户外机器人实测 · 深度学习生态监测 · 档案数字化**
>
> - **GitHub Copilot 开放决策模型接口。** 开发者可在共享上下文里一次提出最多 32 个结构化问题，功能仍为公开预览。
> - **香港 ATEC 机器人总决赛结束。** 20 支队伍参加，Qinglan 队夺冠。赛题考验山路导航、垃圾收集等现场能力。
> - **MuScaRi 用深度学习估计植物物种丰富度。** 在作者使用的独立区域清单验证中，估计误差较传统方法低 55%。
> - **历史学家让 AI 操作缩微胶卷扫描仪。** 新发布的是一次具体设备上的实测，不是新模型发布，也不等于实现了无人档案馆。

采编窗口：12 月 12 日 21:00 至 12 月 13 日 21:00 UTC，截至北京时间 12 月 14 日 05:00。两条只标 12 月 12 日、不显示时分的发布作为跨日补记。

## 热点速览

| # | 新闻标题 | 来源 | 重要度 |
|---|---|---|---|
| 1 | 跨日补记：GitHub Copilot 决策模型进入公开预览，SDK 单次最多提交 32 个共享上下文的结构化问题；官方注明 12 月 12 日，未标时分 | [GitHub Changelog](https://blog.github.com/changelog/2026-12-12-decision-models-in-github-copilot-cli-and-sdk/) | ⭐⭐⭐⭐ |
| 2 | 香港 ATEC 机器人极限挑战 12 月 13 日揭晓：20 支决赛队伍参加，Qinglan 队获约 120 万港元冠军奖金 | [香港中文大学](https://www.cpr.cuhk.edu.hk/en/press/cuhks-atec2026-ai-and-robotics-real-world-extreme-challenge-concludes/) | ⭐⭐⭐⭐ |
| 3 | 《Nature Communications》12 月 13 日发表 MuScaRi：在论文所用独立区域清单上，维管植物丰富度估计误差较传统方法低 55% | [论文原文](https://www.nature.com/articles/s41467-026-79853-3) | ⭐⭐⭐⭐ |
| 4 | 澳大利亚总理在迈阿密提出 AI 企业应协助防御网络风险，预告与行业领导人会谈；到访报道在 12 月 13 日，未将预告视为协议 | [澳大利亚总理办公室](https://www.pm.gov.au/media/doorstop-miami) · [ABC 现场报道](https://www.abc.net.au/news/2026-12-13/pm-demands-ai-companies-help-solve-hacking-wave-ahead-of-g20/107493938) | ⭐⭐⭐ |
| 5 | 跨日补记：历史学家 Mark Humphries 公布真实缩微胶卷扫描试验，AI 通过现有桌面软件控制设备；原文注明 12 月 12 日，未标时分 | [试验者原文](https://generativehistory.substack.com/p/ai-can-operate-microfilm-scanners) | ⭐⭐⭐ |
| 6 | Magnitude 0.3.29 于 12 月 13 日发布：桌面和网页聊天支持图片、文本及可提取文本的 PDF，项目新增 Windows ARM64 原生支持 | [Magnitude 发布说明](https://github.com/magnitudedev/magnitude/releases) | ⭐⭐⭐ |
| 7 | LiteLLM 12 月 13 日更新多个维护分支，分别处理 Bedrock 缓存和多副本环境的费用流水投递问题 | [LiteLLM 发布说明](https://docs.litellm.ai/release_notes/v1.113.4/v1-113-4) | ⭐⭐⭐ |
| 8 | NeurIPS 巴黎议程 12 月 13 日安排 Smart Buildings Challenge，将楼宇控制作为机器学习优化任务；不把竞赛成绩视为建筑节能实绩 | [Google Research 议程](https://research.google/conferences-and-events/google-at-neurips-2026-paris/#competitions) | ⭐⭐⭐ |
| 9 | 《Scientific Reports》12 月 13 日刊发玛湖凹陷案例，用可解释深度学习从测井信息估计页岩矿物含量；结论限于研究场景 | [论文原文](https://www.nature.com/articles/s41598-026-83717-7) | ⭐⭐⭐ |
| 10 | Hermes Agent 于 12 月 13 日发布 Canary 测试包，更新语音任务交接和模型回退提示；不是 12 月 12 日稳定版的重新发布 | [Nous Research 发布说明](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261213T065224Z-v1.0.3) | ⭐⭐⭐ |

## 深度点评

### 🏆 No.1 · Copilot 把分类与路由从聊天里拆出来

[GitHub 发布说明](https://blog.github.com/changelog/2026-12-12-decision-models-in-github-copilot-cli-and-sdk/)

GitHub Copilot 开放决策模型的程序调用预览。SDK 可对同一份上下文一次提出最多 32 个结构化问题，返回各个选项的概率；CLI 也可在非交互模式下调用。功能面向所有 Copilot 套餐，但不会出现在聊天里的模型选择器。

对工程团队，价值不在多了一个聊天模型，而在于可以把「这条 issue 要不要升级」「这个任务该交给哪个流程」分别记录、测试和替换。用真实历史样本查看误报、漏报，以及模型给出 90% 信心时实际答对多少。概率很高也不能替代权限判断或人工审批。

### 🤖 No.2 · 香港机器人赛验证的是户外执行，不只是演示效果

[香港中文大学：ATEC2026 决赛结果](https://www.cpr.cuhk.edu.hk/en/press/cuhks-atec2026-ai-and-robotics-real-world-extreme-challenge-concludes/)

两天内，20 支队伍使用不同机器人挑战山路导航、垃圾收集等任务。Qinglan 队夺冠，奖金约 120 万港元。

同场测试让不同系统面对相近的路面、光照与任务约束。实地比赛能较早暴露感知丢失、停机、抓取失败后恢复不及时等问题，但赛场成绩还不能替代长时间、重复、跨场地的可靠性数据。

### 🌿 No.3 · MuScaRi 把样地和区域估计接起来

[Nature Communications：MuScaRi 论文](https://www.nature.com/articles/s41467-026-79853-3)

作者使用欧洲植被档案的样地数据，建立在多个空间尺度上估计物种丰富度的方法。用独立区域清单验证时，维管植物丰富度估计误差较传统估计方法降低 55%。这是该验证设置下的相对误差变化，不是全球物种调查的通用准确率。

小样地和大区域的物种数量不能简单按面积相乘。这样的估计有助于安排哪些区域值得补做现场调查，但换到采样更稀疏或生态条件不同的地区，模型仍需本地验证。

### 📚 No.4 · AI 操作扫描仪，替代的是一段流程

[Mark Humphries：缩微胶卷扫描试验原文](https://generativehistory.substack.com/p/ai-can-operate-microfilm-scanners)

Humphries 用 Codex 的电脑操作能力，让 GPT‑6.3 Astra 通过现有 Windows 软件控制一台 ScanPro 3000。操作者事先装好胶卷并打开软件，代理调整画面并保存扫描结果。新材料是作者的试验记录，模型本身此前已经发布。

胶卷有时因分隔不明显而漏帧。能观察画面再作调整的代理，介于全人工操作与重写设备驱动之间，但不能用一台机器上的结果代替漏页率、清晰度和人工复核时间的长期测试。

## 行业观察

Copilot 让判断和执行可以分别检查，机器人决赛让不同队伍在相近的环境里接受检验，MuScaRi 则用外部清单测试估计。要判断 AI 是否节省了实际工作量，除了看跑得多快，还要看错误能否被发现、校正，以及人能否接手。
