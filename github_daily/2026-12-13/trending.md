# GitHub Trending 日报 · 2026-12-13

来源：[GitHub Trending 官方日榜](https://github.com/trending)（不限语言）。北京时间 12 月 13 日 05:02 查询，晚于 05:00 截稿线约 2 分钟。GitHub 未标明页面刷新时间；“今日新增”沿用榜单口径，不等于北京时间零点以来的净增。

## 今日焦点

> **代理上下文 · Rust 界面 · 聊天工作流**
>
> - **Context Mode** 蝉联榜首，+1,273⭐，比上期多 804。
> - **GPUI** 从第 14 升至第 2，+648⭐，却比上期少 430。名次和日增并不总是同向。
> - **LangBot** 保持第 3，+926⭐；自托管机器人框架 OpenBot 列第 8，+223⭐。
> - **Ponytail** 保持第 10，+1,110⭐，比上期多 465。

---

## 今日热榜总览

官方日榜共显示 12 项，按原序列示，不用周榜补位。第 4、6、12 名仅保留官方名次。

| 排名 | 仓库 | 描述 | 语言 | 总星数 | 今日新增⭐ | Forks |
|---|---|---|---|---|---|---|
| 1 | [mksglu/context-mode](https://github.com/mksglu/context-mode) | 按需检索工具输出 | JavaScript | 37,551 | +1,273⭐ | 2,519 |
| 2 | [zed-industries/gpui](https://github.com/zed-industries/gpui) | GPU 加速的 Rust GUI 框架 | Rust | 5,784 | +648⭐ | 359 |
| 3 | [langbot-app/LangBot](https://github.com/langbot-app/LangBot) | 多平台聊天机器人与知识库 | Python | 23,677 | +926⭐ | 2,327 |
| 4 | 不列名 | 仅保留官方名次 | — | — | — | — |
| 5 | [PathOfBuildingCommunity/PathOfBuilding-PoE2](https://github.com/PathOfBuildingCommunity/PathOfBuilding-PoE2) | 《流放之路 2》角色配装 | Lua | 2,158 | +108⭐ | 687 |
| 6 | 不列名 | 仅保留官方名次 | — | — | — | — |
| 7 | [koala73/worldmonitor](https://github.com/koala73/worldmonitor) | 地缘、市场和航运看板 | TypeScript | 93,311 | +608⭐ | 14,667 |
| 8 | [CopilotKit/OpenBot](https://github.com/CopilotKit/OpenBot) | 自托管机器人框架 | TypeScript | 15,380 | +223⭐ | 2,004 |
| 9 | [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | 通用 AI 代理框架 | Python | 270,929 | +336⭐ | 61,953 |
| 10 | [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | 编码代理简化实现的技能 | JavaScript | 210,158 | +1,110⭐ | 12,358 |
| 11 | [weave-os/router](https://github.com/weave-os/router) | 按请求选择模型的路由 | Go | 6,192 | +293⭐ | 315 |
| 12 | 不列名 | 仅保留官方名次 | — | — | — | — |

## 重点项目点评

### [Context Mode](https://github.com/mksglu/context-mode)：榜首，+1,273⭐

编码代理往往先拿到大量日志，再从中找少数关键行。项目让完整输出留在本地索引里，代理按词或文件路径检索需要的片段。比起直接截断，这给后续找回细节留了余地。评估时应同时测上下文用量和根因定位成功率。

### [GPUI](https://github.com/zed-industries/gpui)：第 2，+648⭐

它把立即模式和保留模式结合在 GPU 加速的 Rust 框架里。对核心逻辑已经是 Rust 的应用，可以拿同一个带大列表、频繁更新和文本输入的界面做试验，比较渲染成本、事件处理和跨平台输入，而不是只看静态 Demo。

### [LangBot](https://github.com/langbot-app/LangBot) 与 [OpenBot](https://github.com/CopilotKit/OpenBot)：第 3 与第 8

LangBot 把聊天渠道、知识库和工作流放进一个工作区；OpenBot 强调自托管和自行选择代理、模型与工具。用同一份问答资料试两个渠道，除了首轮答复，也能比较权限设置、失败恢复和模型切换需要多少维护。

## 生态观察

Context Mode 控制代理要读多少，Ponytail 控制代理要写多少，LangBot 和 OpenBot 则关注如何接进现有应用。GPUI 名次上升而日增下降，提醒读者榜位、日增和实际采用规模不是一回事。
