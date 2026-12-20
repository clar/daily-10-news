# GitHub Trending 日报 · 2026-12-21

## 今日焦点

> **三维人体建模 · 代理与前端之间的协议 · 任务适配与评测**
>
> - **GNM** 的首个组件围绕可参数化编辑的三维头部模型。
> - **AG-UI** 把工具调用、状态变化和运行进度整理成前端可消费的事件。
> - **Harness²** 研究不重新训练底层模型时，如何改进其任务执行环境。

---

## 今日热榜总览

| 排名 | 仓库 | 描述 | 语言 | 总星数 | 今日新增⭐ | Forks |
|------|------|------|------|--------|-----------|-------|
| 1 | [google/GNM](https://github.com/google/GNM) | 参数化三维头部与感知工具 | Python | 4,024 | +1,241⭐ | 377 |
| 2 | [HiveForensics-AI/knolo-core](https://github.com/HiveForensics-AI/knolo-core) | 可版本化的代理知识包 | JavaScript | 741 | +326⭐ | 310 |
| 3 | [Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic) | 用代码制作发布短片与动画 | TypeScript | 6,665 | +1,368⭐ | 444 |
| 4 | [ag-ui-protocol/ag-ui](https://github.com/ag-ui-protocol/ag-ui) | 代理与前端的事件交互协议 | TypeScript | 23,281 | +91⭐ | 2,061 |
| 5 | [1jehuang/jcode](https://github.com/1jehuang/jcode) | Rust 编码代理运行框架 | Rust | 23,003 | +180⭐ | 2,723 |
| 6 | [antirez/ds4](https://github.com/antirez/ds4) | DeepSeek 4 本地推理引擎 | C | 25,019 | +202⭐ | 2,458 |
| 8 | [google-research/harness2](https://github.com/google-research/harness2) | 代理执行环境适配与评测 | Python | 30,810 | +357⭐ | 3,071 |
| 10 | [fastrepl/anarlog](https://github.com/fastrepl/anarlog) | 本地优先的会议笔记 | Rust | 11,648 | +532⭐ | 931 |
| 11 | [immich-app/immich](https://github.com/immich-app/immich) | 自托管照片与视频管理 | TypeScript | 122,881 | +684⭐ | 7,975 |
| 13 | [debpalash/VoiceStudio](https://github.com/debpalash/VoiceStudio) | 本地转录、配音及有声书工具 | Python | 131,283 | +656⭐ | 14,798 |

来源：[GitHub Trending 官方日榜](https://github.com/trending?since=daily)，北京时间 05:00:03 抓取。表中是选录，跳号保留原始排名；新增星数是官方页面显示值，不是北京时间零点以来的独立统计。

---

## 重点项目点评

### 🥇 [google/GNM](https://github.com/google/GNM) · 改表情与重建头部是两件事

GNM 以 GNM Head 为起点，试图把三维人体模型和从图像感知人体的工具放在同一生态。参数化的价值是把头部形状、表情和姿态变成可调的量，而不是每次修改都重新生成一个不可控的结果。落地时应分别看重建误差、跨镜头一致性以及编辑范围；单张演示效果不能说明三者都好。

### 🧩 [ag-ui-protocol/ag-ui](https://github.com/ag-ui-protocol/ag-ui) · 把进度与状态从聊天文字里拆出来

AG-UI 用类型化事件区分运行状态、文本流、工具调用和状态更新。前端可以用同一个界面呈现不同后端的任务进度，不必解析模型自然语言来猜测操作是否完成。状态快照与增量更新也让恢复界面更可测；具体工具权限仍须由应用本身执行，事件协议并不会替应用审批。

### 🔬 [google-research/harness2](https://github.com/google-research/harness2) · 把执行框架当成一个实验变量

这个研究项目测试在模型之外调整任务执行框架，作者报告了若干特定模型与基准组合的提升。重点不是另一个跨榜单分数，而是同一模型换了执行环境后改善多少。评测结果要与测试配置和额外运行成本一起看，不能直接推导所有模型或生产任务都会变好。

## 生态观察

部分项目着重让输出可编辑，另一些把执行过程做成可观察的事件或可比较的评测。前者的实用标准是能否继续改，后者是更换环境后能否复现；星数是关注度，不是这两种能力的检验结果。
