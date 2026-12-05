# GitHub Trending 日报 · 2026-12-06

来源：[GitHub Trending 官方日榜](https://github.com/trending)（不限语言），上海时间 12 月 6 日约 05:00 查询，对应 12 月 5 日 21:00 UTC。官方未标明页面刷新时间；“今日新增”不是上海时间零点以来的净增。本期页面列出 14 项，未以周榜补齐。

## 今日焦点

> **访问控制 · 本地推理 · 工程技能 · 生成式界面**
>
> - `Infisical/infisical` 榜首，+513⭐，从上期第 7 升至第 1。
> - `jundot/omlx` 第 2，+75⭐，围绕 Apple Silicon 提供本地推理服务。
> - `mattpocock/skills` 第 4，+1,117⭐，本期日增最多，较上期多 374。
> - `thesysdev/openui` 第 9，+969⭐，较上期多 747，尽管名次下降。

## 今日热榜总览

与 12 月 5 日记录的 10 项相比，6 项续榜、8 项是这两次快照之间新进入榜单的项目，不代表历史首次上榜。名次与星数均照录官方，不按增星重排。

| 排名 | 仓库 | 描述 | 语言 | 总星数 | 今日新增⭐ | Forks |
|---|---|---|---|---|---|---|
| 1 | [Infisical/infisical](https://github.com/Infisical/infisical) | 机密、证书和访问权限管理 | TypeScript | 31,728 | +513⭐ | 2,661 |
| 2 | [jundot/omlx](https://github.com/jundot/omlx) | Apple Silicon 本地语言模型推理服务 | Python | 24,363 | +75⭐ | 2,308 |
| 3 | [unslothai/unsloth](https://github.com/unslothai/unsloth) | 本地模型运行与训练工具 | Python | 81,037 | +175⭐ | 7,615 |
| 4 | [mattpocock/skills](https://github.com/mattpocock/skills) | 面向编程代理的研发技能 | Shell | 340,153 | +1,117⭐ | 28,820 |
| 5 | [bitcoin/bitcoin](https://github.com/bitcoin/bitcoin) | Bitcoin Core 节点软件主仓库 | C++ | 91,217 | +309⭐ | 39,601 |
| 6 | [Niko1221/Strata](https://github.com/Niko1221/Strata) | 面向消费级设备的模型推理工具 | C++ | 51,644 | +787⭐ | 5,938 |
| 7 | [ggml-org/llama.cpp](https://github.com/ggml-org/llama.cpp) | 用 C/C++ 实现的语言模型推理 | C++ | 137,475 | +169⭐ | 26,599 |
| 8 | [cursor/plugins](https://github.com/cursor/plugins) | Cursor 插件规范和官方插件 | TypeScript | 21,815 | +276⭐ | 2,704 |
| 9 | [thesysdev/openui](https://github.com/thesysdev/openui) | 以组件约束生成式界面的框架 | TypeScript | 17,866 | +969⭐ | 1,277 |
| 10 | [Alishahryar1/free-claude-code](https://github.com/Alishahryar1/free-claude-code) | 多模型多客户端接入工具 | Python | 76,992 | +388⭐ | 11,995 |
| 11 | [figma/mcp-server-guide](https://github.com/figma/mcp-server-guide) | Figma MCP 官方使用指南 | Python | 2,323 | +36⭐ | 246 |
| 12 | [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) | 为编码代理连接 Chrome DevTools 的 MCP 服务 | TypeScript | 60,856 | +346⭐ | 4,977 |
| 13 | [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md) | 整理多种设计系统的描述文件 | 未显示 | 134,277 | +687⭐ | 14,724 |
| 14 | [ArnasDon/wacrm](https://github.com/ArnasDon/wacrm) | 可自托管的 WhatsApp 客户管理模板 | TypeScript | 3,144 | +156⭐ | 7,277 |

## 重点项目点评

### [Infisical/infisical](https://github.com/Infisical/infisical) · 榜首，+513⭐

**代理可以用凭据，不等于代理应该看到凭据。** 项目将机密、证书与访问管理集中在一处。对有多个自动化流程的团队，值得区分的是让任务借用短期权限，还是让它在日志、上下文或配置文件中接触长期凭据。

可先检查单一任务上权限能否限制到所需资源、能否审计，并在任务取消后撤销。榜首说明受到关注，并不能替代这些边界的实测。

### [jundot/omlx](https://github.com/jundot/omlx) · 第 2，+75⭐

**本地推理不只看能否载入模型，还要看重复请求的成本。** oMLX 面向 Apple Silicon，把连续批处理、SSD 缓存和菜单栏管理放在同一服务里。其侧重点不同于同榜的 llama.cpp：一个更贴近特定硬件上的日常部署体验，另一个是通用的推理实现。

比较时，可固定模型与输入，分别记录冷启动、连续对话和并发请求。一次回答速度快，不代表多轮会话或多人共享也同样稳定。

### [mattpocock/skills](https://github.com/mattpocock/skills) · 第 4，+1,117⭐

**把代码审查关注的证据向前移。** 仓库将测试、调试及领域术语等工程实践变成可复用技能。它本期失去榜首，但新增星数反而较上期更多，说明排名不能替代增星数据。

这类技能值得用真实的小修试验：失败用例能否说明问题、修复后是否能复验、维护者是否少问一轮。流程带来的收益应大于引入的额外时间。

### [thesysdev/openui](https://github.com/thesysdev/openui) · 第 9，+969⭐

**生成式界面有用的前提，是输出仍由产品约束。** OpenUI 让模型在开发者定义的组件及参数范围内组织界面，并支持流式呈现。和 Figma MCP 指南同榜，一个偏应用运行时渲染，另一个偏把设计上下文带进开发工具。

试用时可先选一种结果，例如带来源的比较卡片，检查缺字段如何降级、数据错误如何暴露。生成页面好看不等于信息可靠。

## 生态观察

前十同时出现 oMLX、Unsloth、Strata 和 llama.cpp，本地模型运行比前一期更醒目；生成式界面和工程技能的新增星数仍明显较高。对读者而言，可把这些项目区分成三类问题：模型在哪运行、代理怎样完成工作、结果怎样展示。榜单可以提示关注方向，不能用来证明性能或采用率。
