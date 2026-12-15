# GitHub Trending 日报 · 2026-12-16

来源：[GitHub Trending 官方日榜](https://github.com/trending?since=daily)（不限语言）。北京时间 12 月 16 日 05:04:39 获取快照；“今日新增”采用榜单口径，不等于北京时间零点以来净增。

## 今日焦点

> **视频模板 · 编码工作流 · 代理上下文 · Rust 应用**
>
> - **HyperFrames** 位列第 2，新增 3,188 星，以 HTML 描述画面并渲染视频。
> - **Horizon** 位列第 4，新增 1,215 星，继续推进 Rust 版 Minecraft 兼容实现。
> - **Context Mode** 位列第 7，新增 970 星，聚焦在代理上下文之外保留长输出。
> - **OpenAI Plugins** 位列第 11，新增 232 星，是昨日榜上旧 Skills 示例库指向的新目录。

## 今日热榜总览

官方日榜共显示 11 项，保留原始名次，部分项目不列名，不用其他榜单补位。

| 排名 | 仓库 | 描述 | 语言 | 总星数 | 今日新增⭐ | Forks |
|---|---|---|---|---|---|---|
| 1 | 不列名 | 仅保留官方名次 | — | — | — | — |
| 2 | [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) | 用网页代码描述和渲染视频 | TypeScript | 106,489 | +3,188⭐ | 10,071 |
| 3 | [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | 通用 AI 代理框架 | Python | 272,931 | +671⭐ | 62,540 |
| 4 | [horizon-rust/horizon](https://github.com/horizon-rust/horizon) | 以 Rust 重写 Minecraft 兼容实现 | Rust | 13,862 | +1,215⭐ | 2,547 |
| 5 | 不列名 | 仅保留官方名次 | — | — | — | — |
| 6 | [obra/superpowers](https://github.com/obra/superpowers) | 面向编码代理的软件开发流程与技能 | Shell | 338,434 | +589⭐ | 30,202 |
| 7 | [mksglu/context-mode](https://github.com/mksglu/context-mode) | 在本地索引代理工具的长输出 | JavaScript | 41,082 | +970⭐ | 2,720 |
| 8 | [shiyu-coder/Kronos](https://github.com/shiyu-coder/Kronos) | 面向金融序列的基础模型 | Python | 49,415 | +109⭐ | 8,273 |
| 9 | [mattpocock/skills](https://github.com/mattpocock/skills) | 工程开发技能示例集合 | Shell | 348,138 | +904⭐ | 29,572 |
| 10 | [danieldaeschle/rusty-teams](https://github.com/danieldaeschle/rusty-teams) | 第三方 Microsoft Teams 聊天客户端 | Rust | 1,754 | +616⭐ | 208 |
| 11 | [openai/plugins](https://github.com/openai/plugins) | OpenAI 插件与技能示例目录 | JavaScript | 9,106 | +232⭐ | 1,186 |

## 重点项目点评

### [HyperFrames](https://github.com/heygen-com/hyperframes)：第 2 名，+3,188⭐

相比昨天榜单显示的 +1,923 星，今天页面显示的增量更高；两者是滚动口径，不应相加作为两日净增。把画面写成可版本管理的代码，尤其适合定期更新数字和文案的短片。它减少的是反复手工调整的成本，不替代成片审查。

### [Horizon](https://github.com/horizon-rust/horizon)：第 4 名，+1,215⭐

项目把特定版本的 Minecraft 实现带到 Rust。重写是否可用，不取决于语言本身，而取决于客户端兼容、现有世界能否正确加载，以及同样负载下的实测表现。榜单新增星标不是性能测试。

### [Superpowers](https://github.com/obra/superpowers)：第 6 名，+589⭐

这类技能把设计、验证和审查等工程习惯写成代理可重复执行的步骤。团队试用时值得先挑一项经常返工的小任务，看测试和实际交付是否改善，而不是只比较生成的计划有多详尽。

### [OpenAI Plugins](https://github.com/openai/plugins)：第 11 名，+232⭐

昨日榜上的旧 [Skills 示例库](https://github.com/openai/skills) 已指向这个目录。两日榜单分别呈现旧入口和新入口受到关注，并不表示旧库恢复维护。试用外部示例时，适合先确认所需权限和依赖，再迁入日常工作区。

## 生态观察

代理相关项目同时出现在框架、开发技能和上下文管理三个层级。区分它们解决的是运行环境、做事步骤还是长输出占用问题，比单凭星数比较谁更适合现有工作流有用。
