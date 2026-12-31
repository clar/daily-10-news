# GitHub Trending 日报 · 2027-01-01

## 今日焦点

> **Agent 技能复用 · 游戏与视频创作 · 持久化工作流 · 实时多模态**
>
> - **`0x0funky/agent-sprite-forge`** 日榜第一，新增 +1,251⭐，将智能体延伸到二维游戏资产生产。
> - **`mattpocock/skills`** 新增 +1,482⭐，开发者持续关注可复用软件工程方法。
> - **`shinyobjectz/raea`** 新增 +430⭐，支持用 TypeScript 和本地 GPU 渲染视频、动态图形及游戏。
> - **`OpenBMB/MiniCPM-o`** 新增 +208⭐，12 月 29 日公开 MiniCPM-o 5.5 权重和部署指南。

---

## 今日热榜总览

数据来自 [GitHub Trending 日榜](https://github.com/trending?since=daily)，北京时间 2027-01-01 05:00:30 开始采集。官方页面本次仅列出 11 个仓库，下表选录 8 项，保留原榜名次（缺位 3、5、10），不以其他时间或周期榜单补数。新增星数是官方 stars today 指标，并非北京时间零点以来自行统计。

| 排名 | 仓库 | 描述 | 语言 | 总星数 | 今日新增⭐ | Forks |
|------|------|------|------|--------|-----------|-------|
| 1 | [0x0funky/agent-sprite-forge](https://github.com/0x0funky/agent-sprite-forge) | Agent 二维角色、动作、地图和游戏素材 | Python | 15,855 | +1,251⭐ | 1,286 |
| 2 | [mattpocock/skills](https://github.com/mattpocock/skills) | 模块化软件工程 Agent 技能库 | Shell | 363,497 | +1,482⭐ | 30,736 |
| 4 | [opendatalab/MinerU](https://github.com/opendatalab/MinerU) | 复杂文档转为 Markdown 和 JSON | Python | 90,484 | +971⭐ | 7,267 |
| 6 | [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) | 将公开网页整理为 Agent 可用的信息 | TypeScript | 227,257 | +1,192⭐ | 11,847 |
| 7 | [shinyobjectz/raea](https://github.com/shinyobjectz/raea) | 本地 GPU 视频、图形和游戏渲染 | TypeScript | 9,406 | +430⭐ | 681 |
| 8 | [hatchet-dev/hatchet](https://github.com/hatchet-dev/hatchet) | 后台任务及持久化工作流编排 | Go | 8,711 | +22⭐ | 594 |
| 9 | [bytedance/deer-flow](https://github.com/bytedance/deer-flow) | 长期运行的研究、编程和创作智能体框架 | Python | 88,207 | +403⭐ | 12,641 |
| 11 | [OpenBMB/MiniCPM-o](https://github.com/OpenBMB/MiniCPM-o) | 实时全双工多模态模型 | Python | 27,996 | +208⭐ | 2,203 |

---

## 重点项目点评

### 🥇 [0x0funky/agent-sprite-forge](https://github.com/0x0funky/agent-sprite-forge) — 今日榜首，+1,251⭐

**游戏素材生成，从单张图片转向完整制作流程**

项目 README 展示八种视觉表现方式及角色、动作、特效和分层场景的制作案例。核心是把角色外观、连续动作和可组合场景变成反复使用的资源。示范游戏的代码与艺术素材并不包含在仓库许可证授权范围内。

项目昨日位居日榜第二，今日升至第一，体现短期关注度持续，但不同时间的 stars today 不宜直接累加。开发者应关注素材能否保持一致性、便于修改、减少返工。

---

### 🥈 [mattpocock/skills](https://github.com/mattpocock/skills) — +1,482⭐

**把工程经验沉淀成可组合技能**

项目将需求澄清、领域建模等工程方法拆成可调整技能，支持 Claude Code、Codex、Copilot 等工具。README 区分自动更新的插件和本地技能文件，并支持固定版本。

基础模型已经能生成大量代码，团队的难题转向明确目标、控制流程和验证结果。技能库价值在于能否帮助反复正确交付，更新来源、版本和项目影响同样值得管理。

---

### 🥉 [shinyobjectz/raea](https://github.com/shinyobjectz/raea) — +430⭐

**视频生产开始拥有类似软件开发的可复用组件**

README 将视频、动态图形、广告和游戏表达为可编辑 TypeScript 场景，结合 Solid、Three.js 支持本地 GPU 渲染，展示浏览器预览、批注和版本管理方式。

系列短视频和多版本广告可以共享素材与制作逻辑，修改字幕、场景或参数时不必重组全片。维护方公布的重复片段复用加速案例依赖特定硬件、内容与版本，不宜推广为普遍性能结论。

---

### 🔧 [hatchet-dev/hatchet](https://github.com/hatchet-dev/hatchet) — +22⭐

**长任务的可靠性依赖模型之外的基础设施**

README 和[官方文档](https://docs.hatchet.run)描述后台任务、定时触发、重试、DAG 编排及持久化执行；以 PostgreSQL 存储运行状态与观测数据，支持自行托管。

持续几分钟甚至数小时的任务，不宜仅依赖模型处理外部服务故障或进程中断。独立编排层便于区分模型错误和执行环境故障，采用时仍应测试幂等性、恢复及数据库负载。

---

### 🎙️ [OpenBMB/MiniCPM-o](https://github.com/OpenBMB/MiniCPM-o) — +208⭐

**全双工多模态交互与后台任务执行结合**

README 显示 MiniCPM-o 5.5 于 12 月 23 日推出 API，29 日公开权重及部署指南，架构为 35B-A3B MoE（约 350 亿总参数、30 亿激活参数），目标是处理音视频同时保持对话、推理及工具调用。维护者展示了 M4 iPad 本地推理案例。

长操作交由后台智能体而模型维持实时交互，是值得关注的分工。项目指出目前自身不支持完整端到端电脑操作，需要搭配后台模型或智能体；实时对话、任务成功率与设备性能须分别评估。

---

## 生态观察

技能定义方法、文档提供信息、工作流维持执行、创作工具输出成品、多模态模型改善交互。随着基础能力成熟，差异化可能越来越体现在工作流可靠性、资源复用和交付质量。GitHub 星数体现关注度，不能直接等同真实使用规模或商业表现。
