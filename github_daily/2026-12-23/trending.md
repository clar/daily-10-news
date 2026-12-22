# GitHub Trending 日报 · 2026-12-23

## 今日焦点

> **计算机操作代理 · 参数化三维角色 · 可迭代的代理框架**
>
> - **NVIDIA/NOCA** 今日新增 2,494 星，研究如何在隔离环境中评估代理操作。
> - **google/GNM** 今日新增 2,300 星，12 月 21 日发布的全身模型预览为新一轮关注提供了背景。
> - **google-research/harness2** 今日新增 516 星，关注不改模型权重、改善代理运行框架的研究方向。

---

## 今日热榜总览

| 排名 | 仓库 | 描述 | 语言 | 总星数 | 今日新增⭐ | Forks |
|------|------|------|------|--------|-----------|-------|
| 1 | [NVIDIA/NOCA](https://github.com/NVIDIA/NOCA) | 隔离机器上的通用计算机操作代理 | Python | 8,338 | +2,494⭐ | 754 |
| 2 | [google/GNM](https://github.com/google/GNM) | 参数化三维人体及感知工具 | Python | 8,112 | +2,300⭐ | 728 |
| 3 | [deepseek-ai/3FS](https://github.com/deepseek-ai/3FS) | 面向 AI 的分布式文件系统 | C++ | 12,072 | +568⭐ | 1,291 |
| 5 | [google/skills](https://github.com/google/skills) | Google 产品与技术代理技能集 | Python | 26,668 | +109⭐ | 2,230 |
| 6 | [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) | 个人交易研究代理 | Python | 42,338 | +829⭐ | 6,744 |
| 8 | [google-research/harness2](https://github.com/google-research/harness2) | 递归优化代理运行环境的框架 | Python | 32,269 | +516⭐ | 3,195 |
| 9 | [alibaba/open-code-review](https://github.com/alibaba/open-code-review) | 结合规则和模型的代码质量审查 | Go | 59,938 | +55⭐ | 4,650 |
| 11 | [MengTo/Skills](https://github.com/MengTo/Skills) | 设计开发方面的 AI 代理技能 | HTML | 13,079 | +918⭐ | 1,394 |
| 12 | [1jehuang/jcode](https://github.com/1jehuang/jcode) | 多代理编码运行框架 | Rust | 23,703 | +336⭐ | 2,778 |
| 13 | [twbs/bootstrap](https://github.com/twbs/bootstrap) | 响应式网页前端框架 | JavaScript | 175,343 | +16⭐ | 78,576 |
| 14 | [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | 跨平台界面设计辅助技能 | Python | 167,156 | +415⭐ | 17,491 |
| 15 | [fastrepl/anarlog](https://github.com/fastrepl/anarlog) | 本地优先的会议笔记 | Rust | 13,167 | +803⭐ | 1,002 |

数据来源：[GitHub Trending 官方日榜](https://github.com/trending?since=daily)，北京时间 05:00:05 获取；从原始前 15 项中选录，保留原始排名，未选项目不补位。新增星数为页面统计窗口所示，并非北京时间当日零点至现在。

---

## 重点项目点评

### 🥇 [NVIDIA/NOCA](https://github.com/NVIDIA/NOCA) — +2,494⭐

**将「能操作电脑」变成可以观测的实验**

NOCA 是 NVIDIA 面向计算机操作代理的实验工具。根据项目说明，它把代理运行环境与供其操作的目标机器分开，覆盖桌面应用、浏览器以及终端等一般办公和开发任务。研究人员可以比较不同模型在规划、执行过程中的表现，同时审视操作记录、审批及任务结果。

价值不只在于让模型点鼠标或输入文字，而在于把环境、工具审批与完成质量也纳入评估。对同一业务任务而言，成功一次不等于可以放心长期执行；误操作率、所需人工介入及可恢复性才决定代理适不适合投入日常使用。

---

### 🥈 [google/GNM](https://github.com/google/GNM) — +2,300⭐

**三维人体模型从头部扩展到全身**

Google 的 GNM 是参数化人体几何模型及感知工具集合。官方 README 记录 12 月 17 日推出头部感知工具，12 月 21 日再公开全身模型预览；前者用于从单幅彩色图像或单目视频拟合三维头部，后者把全身、头部与手部几何置于统一表示中。

相对单纯生成一张角色图，参数化模型强调几何与姿态能够独立调整，在动画、虚拟角色与三维应用开发中更容易复用。全身模型当前仍是预览版本，后续值得观察不同体型与动作上的泛化效果以及下游工具的兼容性，而不是直接根据星数推断生产可用性。

---

### 🔧 [google-research/harness2](https://github.com/google-research/harness2) — +516⭐

**模型不变，仍有优化空间**

这个研究框架将模型外部的任务执行系统视为优化对象。项目 README 报告了在专业任务基准上的多种实验结果：即使固定模型权重，重新组织工具协作与上下文仍有可能提升完成质量。结果取决于基准、所选模型及计算预算，并非通用生产效率保证。

这说明代理能力评估不能只比较模型名称或参数量，还要比较执行框架对任务质量、耗时和成本的实际影响。要把实验改进转化为日常收益，需要在独立任务集、固定评估条件下比较基线，并保留人工验收环节。

---

## 生态观察

今天榜单的主要信号，是开源社区仍在从单独调用模型向可复用工具、可测量代理工作流以及三维媒体基础设施扩展。高星数只能表明关注度；框架是否容易集成、运行是否稳定、结果是否能复核，仍需在实际任务里验证。
