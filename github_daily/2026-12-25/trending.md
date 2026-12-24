# GitHub Trending 日报 · 2026-12-25

## 今日焦点

> **多平台代理 · Gemini 技能库 · 跨设备开发 · 运行权限治理**
>
> - **stablyai/orca** 日榜新增 3,015 星，代理竞争进入工作流管理。
> - **google-gemini/demolab** 日榜新增 550 星，模型演示逐步成为可复用工作方法。
> - **pingdotgg/t3code** 日榜新增 1,050 星，同一开发任务可跨设备连续协作。
> - **anthropics/sandbox-runtime** 日榜新增 429 星，主动代理需要最小权限边界。

---

## 今日热榜总览

数据：GitHub 官方 [Trending 日榜](https://github.com/trending?since=daily)，北京时间 2026-12-25 05:00:04 抓取。保留原始排名，选择与软件开发及生产力相关的项目（榜单存在排名跳号）。

| 排名 | 仓库 | 描述 | 语言 | 总星数 | 今日新增⭐ | Forks |
|------|------|------|------|--------|-----------|-------|
| 1 | [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | 跨平台界面与交互设计技能 | Python | 169,825 | +1,267⭐ | 17,699 |
| 2 | [google-gemini/demolab](https://github.com/google-gemini/demolab) | Gemini 交互演示与研究可视化技能 | JavaScript | 9,289 | +550⭐ | 586 |
| 3 | [google/skills](https://github.com/google/skills) | Google 产品和技术的代理技能 | Python | 27,379 | +265⭐ | 2,269 |
| 4 | [NVIDIA/NOCA](https://github.com/NVIDIA/NOCA) | 隔离机器上的计算机操作代理研究工具 | Python | 12,164 | +1,654⭐ | 1,021 |
| 5 | [earendil-works/pi](https://github.com/earendil-works/pi) | 可扩展编码代理工具集 | TypeScript | 129,358 | +424⭐ | 16,805 |
| 6 | [stablyai/orca](https://github.com/stablyai/orca) | 多平台编码代理与任务管理 | TypeScript | 210,562 | +3,015⭐ | 13,667 |
| 8 | [f/prompts.chat](https://github.com/f/prompts.chat) | 可自托管提示词社区与收集工具 | MDX | 181,033 | +146⭐ | 22,923 |
| 10 | [alibaba/open-code-review](https://github.com/alibaba/open-code-review) | 混合规则与模型的代码质量审查 | Go | 60,802 | +440⭐ | 4,702 |
| 11 | [BerriAI/litellm](https://github.com/BerriAI/litellm) | 统一模型接口和 AI 网关 | Python | 65,760 | +80⭐ | 14,377 |
| 12 | [fastrepl/anarlog](https://github.com/fastrepl/anarlog) | 本地优先的会议笔记 | Rust | 14,100 | +378⭐ | 1,052 |
| 13 | [anthropics/skills](https://github.com/anthropics/skills) | 公共 Agent Skills 仓库 | Python | 211,806 | +417⭐ | 24,696 |
| 14 | [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | 跨设备的编码代理统一界面 | TypeScript | 110,839 | +1,050⭐ | 18,334 |
| 15 | [anthropics/sandbox-runtime](https://github.com/anthropics/sandbox-runtime) | 进程级文件系统与网络限制工具 | TypeScript | 8,315 | +429⭐ | 750 |

---

## 重点项目点评

### 🥇 [stablyai/orca](https://github.com/stablyai/orca) — +3,015⭐

**从一次编码对话到可管理的任务组合**

Orca 的 README 介绍了使用本机或远程设备上的现有编码代理、通过统一桌面界面看任务与差异，并从 Slack 或手机发起工作等功能。

如果一项开发工作跨越几个小时，真正的摩擦点往往在任务交接、审查与环境切换，而不是模型能否生成一段代码。因此这类工具的关键指标是能否减少人工协调，同时保留清晰的审核与权限。

---

### 🥈 [google-gemini/demolab](https://github.com/google-gemini/demolab) — +550⭐

**演示制作经验正在被整理为技能**

Gemini DemoLab 将 Gemini 团队制作网页、交互演示、研究视觉图表和深度研究的经验整理成代理技能。项目自述在其测试中，使用深度研究技能的输出在超过 90% 的盲评比较中更受评审青睐。这是该团队的实验结果，不等于独立复现。

它的意义在于将设计规范、协作步骤与验收方法做成可调用的工程资产：模型只是执行者之一，任务方法的标准化可能更有利于提高产出一致性。

---

### 🥉 [pingdotgg/t3code](https://github.com/pingdotgg/t3code) — +1,050⭐

**手机不是另一个开发环境，而是连续协作入口**

T3 Code 把已部署在开发者机器上的编码代理连接到桌面、Web 与手机界面，README 还介绍了在不同会话中管理 Git 工作树、查看差异以及审核命令的功能。

与另一个模型聊天客户端不同，这类控制面把代码状态、执行环境和人工决策放到同一个任务上下文中。项目可用性还取决于网络、终端状态和审查流程是否足够可靠。

---

### 🔍 [anthropics/sandbox-runtime](https://github.com/anthropics/sandbox-runtime) — +429⭐

**以操作系统的权限约束作为独立防线**

Anthropic 的 Sandbox Runtime 是用于限制进程文件系统和网络权限的轻量级工具，官方将其标为研究预览版。它定位于需要运行命令、连接 MCP 服务或操作本机资源的开发流程。

代理能够自主调用工具时，单靠自然语言约束不足以形成稳定边界。将访问能力与模型解耦可以减少意外访问的风险；不过运行时仍需配合最小权限、清晰的审批规则与真实环境验证。

## 生态观察

榜单中，设计技能、编码代理控制面、模型网关和权限治理同时出现。相比只看单个模型的参数或排行榜，开发者兴趣正在延伸到如何用现有模型搭建完整、可审查的工作流。特别是统一模型接口的 LiteLLM 与可扩展代理工具集 Pi，也说明模型选择和成本追踪逐渐成为独立基础设施问题。GitHub 日榜是实时社区热度快照，不代表软件已经成熟，更不能直接等同于实际部署量。
