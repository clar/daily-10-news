# GitHub Trending 日报 · 2026-12-17

来源：[GitHub Trending 官方日榜](https://github.com/trending?since=daily)（不限语言）。北京时间 12 月 17 日 05:00:05 获取快照；“今日新增”沿用榜单口径，不等于北京时间零点以来净增。

## 今日焦点

> **代理插件 · 桌面工具 · 视频模板 · 推理后端**
>
> - **plugins** 位列第 1，新增 621 星，OpenAI 的 Codex 插件示例目录。
> - **rusty-teams** 位列第 2，新增 830 星，非官方 Microsoft Teams 桌面客户端。
> - **hyperframes** 位列第 3，新增 2,126 星，用 HTML 编排和渲染视频。
> - **passenger** 位列第 7，新增 521 星，基于 Avalonia 的跨平台 C#/.NET IDE。
> - **vllm-ascend** 位列第 10，新增 6 星，vLLM 的华为昇腾硬件插件。

## 今日热榜总览

官方日榜共显示 12 项，保留原始排名；部分条目不列名，不从其他榜单补位。

| 排名 | 仓库 | 描述 | 语言 | 总星数 | 今日新增⭐ | Forks |
|---|---|---|---|---|---|---|
| 1 | [openai/plugins](https://github.com/openai/plugins) | OpenAI 的 Codex 插件示例目录 | JavaScript | 9,960 | +621⭐ | 1,255 |
| 2 | [danieldaeschle/rusty-teams](https://github.com/danieldaeschle/rusty-teams) | 非官方 Microsoft Teams 桌面客户端 | Rust | 2,513 | +830⭐ | 287 |
| 3 | [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) | 用 HTML 编排和渲染视频 | TypeScript | 108,387 | +2,126⭐ | 10,206 |
| 4 | [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice) | Claude Code 开发实践示例 | HTML | 71,140 | +899⭐ | 7,015 |
| 5 | [mattpocock/skills](https://github.com/mattpocock/skills) | 面向软件工程的代理技能示例 | Shell | 349,473 | +1,313⭐ | 29,678 |
| 6 | 不列名 | 仅保留官方名次 | — | — | — | — |
| 7 | [Zaneris/passenger](https://github.com/Zaneris/passenger) | 基于 Avalonia 的跨平台 C#/.NET IDE | C# | 1,833 | +521⭐ | 133 |
| 8 | [horizon-rust/horizon](https://github.com/horizon-rust/horizon) | 以 Rust 重写 Minecraft 26.3 | Rust | 14,746 | +1,040⭐ | 2,601 |
| 9 | [jamwithai/production-agentic-rag-course](https://github.com/jamwithai/production-agentic-rag-course) | 面向生产环境的 Agentic RAG 课程 | Python | 10,845 | +170⭐ | 2,347 |
| 10 | [vllm-project/vllm-ascend](https://github.com/vllm-project/vllm-ascend) | vLLM 的华为昇腾硬件插件 | Python | 3,338 | +6⭐ | 3,054 |
| 11 | [aquasecurity/trivy](https://github.com/aquasecurity/trivy) | 依赖、容器及配置的防御性扫描工具 | Go | 40,427 | +77⭐ | 1,059 |
| 12 | [gofiber/fiber](https://github.com/gofiber/fiber) | 受 Express 启发的 Go Web 框架 | Go | 40,631 | +124⭐ | 2,294 |

## 重点项目点评

### [openai/plugins](https://github.com/openai/plugins)：第 1 名，+621⭐

**用清单组织技能与应用连接**

昨日快照中它位列第 11。README 展示了把技能、应用连接和 MCP 服务放进同一插件包的方式，示例涵盖设计和移动端开发。

它的实用价值在于提供可对照的组织方式，而不是把所有示例一股脑装上。团队可先选一个有明确输入、输出及权限边界的流程，验证打包后是否真的更容易交接。

### [danieldaeschle/rusty-teams](https://github.com/danieldaeschle/rusty-teams)：第 2 名，+830⭐

**Rust 原生 Teams 客户端**

这个 Rust 客户端面向 Windows、Linux 和 macOS，支持聊天与频道，README 还列出本地搜索。它不是微软官方客户端。

第三方客户端不只比启动速度。它依赖可能变化的 Teams 网页接口，企业用户还要看组织是否允许、登录策略是否兼容，以及消息缓存如何管理。

### [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes)：第 3 名，+2,126⭐

**把视频版式变成可复用模板**

项目用 HTML 描述画面并渲染成视频。它让一套画面布局可以像代码一样做版本管理、复用与审查。

它较适合固定版式、经常更新文案或数字的视频。值不值得采用，要看同一模板连续出片时节约了多少手工改版时间，以及是否仍能准确控制画面和字幕。

### [Zaneris/passenger](https://github.com/Zaneris/passenger)：第 7 名，+521⭐

**把 .NET 编辑、调试与代理连接放在一起**

Passenger 以 Avalonia 构建界面，用 Roslyn 提供 C# 语言能力，并提供热重载调试、CPU 和内存分析、XAML 工具及面向编码代理的 MCP 服务。

它是否能接手日常工作，适合用真实 .NET 解决方案检验：跨项目重构、断点调试和桌面界面修改是否顺畅，比先试一个空项目更有说服力。

### [vllm-project/vllm-ascend](https://github.com/vllm-project/vllm-ascend)：第 10 名，+6⭐

**vLLM 推理后端适配华为昇腾**

项目以独立插件给 vLLM 增加华为昇腾支持。硬件插件有助于保留上层接口，但不能把硬件兼容直接等同于性能一致。

评估迁移时，可用同一模型、精度与真实请求长度，对比首 token 延迟、稳态吞吐和内存占用；还要确认已有监控是否能找到实际瓶颈。

## 生态观察

插件目录、原生桌面应用和推理硬件适配解决的是三类不同的迁移成本：把团队流程带到代理里、把日常工具带到不同平台、把同一套推理接口带到另一种硬件。榜单能说明这些方向有人关注，不能替代兼容性和负载测试。
