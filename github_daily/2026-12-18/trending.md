# GitHub Trending 日报 · 2026-12-18

来源：[GitHub Trending 官方日榜](https://github.com/trending?since=daily)（不限语言）。北京时间 12 月 18 日 05:04:41 完成快照抓取。“今日新增”采用榜单原口径，不是按北京时间午夜重新计算的星数。

## 今日焦点

> **代理插件 · 工程实践 · Gemini API · Go Web 框架**
>
> - **plugins** 连续两个日报快照排名第一，榜单显示新增 1,238 星。
> - **skills** 由昨日第 5 升至第 2，新增 1,341 星。
> - **gemini-skills** 进入今日快照第 4，新增 242 星，聚焦 Gemini API 与 SDK。
> - **Fiber** 由昨日第 12 升到第 6，新增 388 星。
> - **Superpowers** 排第 11，新增 576 星，提供从设计到测试的编码代理工作流。

## 今日热榜总览

官方日榜快照共 11 项，保留原名次；不列名的条目不从别榜补位。

| 排名 | 仓库 | 描述 | 语言 | 总星数 | 今日新增⭐ | Forks |
|---|---|---|---|---|---|---|
| 1 | [openai/plugins](https://github.com/openai/plugins) | OpenAI 的 Codex 插件目录 | JavaScript | 11,115 | +1,238⭐ | 1,331 |
| 2 | [mattpocock/skills](https://github.com/mattpocock/skills) | 面向软件工程的编码代理技能 | Shell | 350,725 | +1,341⭐ | 29,737 |
| 3 | [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice) | Claude Code 开发实践示例 | HTML | 72,370 | +1,270⭐ | 7,094 |
| 4 | [google-gemini/gemini-skills](https://github.com/google-gemini/gemini-skills) | Gemini API、SDK 和模型交互技能 | Python | 5,883 | +242⭐ | 637 |
| 5 | [danieldaeschle/rusty-teams](https://github.com/danieldaeschle/rusty-teams) | 非官方 Microsoft Teams 桌面客户端 | Rust | 3,020 | +669⭐ | 322 |
| 6 | [gofiber/fiber](https://github.com/gofiber/fiber) | 受 Express 启发的 Go Web 框架 | Go | 40,935 | +388⭐ | 2,249 |
| 7 | [commaai/openpilot](https://github.com/commaai/openpilot) | 面向部分车型的开源驾驶辅助系统 | Python | 65,227 | +264⭐ | 11,571 |
| 8 | [aquasecurity/trivy](https://github.com/aquasecurity/trivy) | 面向容器、依赖及配置的防御性扫描工具 | Go | 40,776 | +366⭐ | 1,078 |
| 9 | [Zaneris/passenger](https://github.com/Zaneris/passenger) | 跨平台 C#/.NET IDE | C# | 2,137 | +388⭐ | 150 |
| 10 | 不列名 | 仅保留官方名次 | — | — | — | — |
| 11 | [obra/superpowers](https://github.com/obra/superpowers) | 面向编码代理的技能框架与开发流程 | Shell | 339,727 | +576⭐ | 30,253 |

## 重点项目点评

### [openai/plugins](https://github.com/openai/plugins)：第 1 名，+1,238⭐

**把技能与外部连接打包**

仓库展示了 Codex 插件如何组织技能和应用连接。对已经写了不少团队提示词的开发组，先挑一个反复用到的流程试打包，比较交接时是否少了手工配置，同时确认插件要求的访问范围没有跟着扩大。

### [mattpocock/skills](https://github.com/mattpocock/skills)：第 2 名，+1,341⭐

**把工程习惯写成可复用指引**

个人用的工程技能可以成为团队流程的起点，但不宜原样搬进每个仓库。挑一项与现有流程重合的技能，用同一类任务比较是否减少了来回确认或审查返工，再决定是否保留。

### [google-gemini/gemini-skills](https://github.com/google-gemini/gemini-skills)：第 4 名，+242⭐

**用 API 技能补模型对版本变化的知识缺口**

仓库列出独立的 Gemini CLI、嵌入与检索、实时音视频等技能。比起把所有资料塞进一个长提示词，这种划分便于只给代理当前任务所需的接口说明。真正接入前，仍应在项目锁定的 SDK 版本上跑一个最小调用，检查参数和返回类型。

### [gofiber/fiber](https://github.com/gofiber/fiber)：第 6 名，+388⭐

**给熟悉 Express 的开发者一条 Go 路线**

Fiber 在 Go 里提供接近 Express 风格的路由与中间件写法。是否值得迁移，要看现有认证、日志和监控是否能直接复用，以及在真实请求上的延迟，而不只是空路由的吞吐量。

### [obra/superpowers](https://github.com/obra/superpowers)：第 11 名，+576⭐

**把设计确认、实现计划和测试做成明确步骤**

README 把讨论方案、拆分任务和测试驱动列为主要环节。跨模块改动更可能从这些步骤里获益；修一处小错误时，完整流程反而可能花掉比修复更多的时间。

## 生态观察

今日前三都是把编码代理用法整理成可复用材料的项目，但用途不同：插件目录解决如何分发，工程技能解决如何重复执行，实践示例解决如何起步。评估这些项目时，拿同一种真实任务比较完成时间、返工次数和必要权限，比只看安装量或星数有用。
