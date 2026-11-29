# GitHub Trending 日报 · 2026-11-30

本期截稿线为上海时间 11 月 30 日 05:00（11 月 29 日 21:00 UTC）。[GitHub Trending 官方日榜](https://github.com/trending)为上海时间约 05:03 查询所见，略晚于截稿线；官方未标记刷新时间，不能据此还原 05:00 的精确榜单。不限语言，“今日新增”沿用页面口径，不等于上海时间自然日净增。

## 今日焦点

> **工程流程 · 应用发布 · 代理接口 · 团队知识库**
>
> - `obra/superpowers` 第 2，+825⭐，比上期多 16。
> - `mjmirza/app-store-compliance` 第 12，+717⭐，比上期少 190，仍高于多数列示项目。
> - `HKUDS/CLI-Anything` 第 3，+617⭐，比上期多 56，是上述四个项目中增幅最大的。
> - `toeverything/AFFiNE` 第 14，+461⭐，总体星数超过 8 万。

---

## 今日热榜总览

前 15 名全部续榜，名次与 11 月 29 日快照一致。末列比较两次页面所示“今日新增”，不是两次总星数相减；第 1 名只保留名次。

| 排名 | 仓库 | 描述 | 语言 | 总星数 | 今日新增⭐ | Forks | 今日新增较上期 |
|------|------|------|------|--------|-----------|-------|----------------|
| 1 | 不列名 | 保留官方名次 | 不披露 | 不披露 | 不披露 | 不披露 | 不披露 |
| 2 | [obra/superpowers](https://github.com/obra/superpowers) | 编程代理的工程流程与技能 | Shell | 329,730 | +825⭐ | 29,369 | +16 |
| 3 | [HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything) | 为已有应用构建命令行接口 | Python | 68,058 | +617⭐ | 6,313 | +56 |
| 4 | [jingyaogong/minimind](https://github.com/jingyaogong/minimind) | 从零训练小型语言模型的教程 | Python | 72,904 | +355⭐ | 9,611 | -36 |
| 5 | [cursor/plugins](https://github.com/cursor/plugins) | Cursor 插件规范和官方插件 | TypeScript | 20,331 | +177⭐ | 2,365 | -37 |
| 6 | [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) | 网页检索、抓取及结构化提取 | TypeScript | 212,817 | +657⭐ | 11,294 | -60 |
| 7 | [nginx/nginx](https://github.com/nginx/nginx) | 开源 Web 服务器和反向代理 | C | 33,842 | +96⭐ | 8,578 | -35 |
| 8 | [openvinotoolkit/openvino](https://github.com/openvinotoolkit/openvino) | 模型推理优化与部署工具 | C++ | 13,136 | +100⭐ | 3,910 | -11 |
| 9 | [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design) | HTML 和 SVG 图解设计技能 | HTML | 75,372 | +532⭐ | 5,167 | +33 |
| 10 | [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) | 汇总多平台近期公开讨论 | Python | 77,342 | +556⭐ | 6,945 | +37 |
| 11 | [google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills) | 与 Stitch MCP 配合的设计技能 | TypeScript | 14,213 | +329⭐ | 1,748 | +36 |
| 12 | [mjmirza/app-store-compliance](https://github.com/mjmirza/app-store-compliance) | 移动应用商店提交前检查 | Shell | 9,086 | +717⭐ | 744 | -190 |
| 13 | [Tracer-Cloud/opensre](https://github.com/Tracer-Cloud/opensre) | 面向 CI/CD 可靠性的代理 | Python | 16,640 | +308⭐ | 2,262 | +38 |
| 14 | [toeverything/AFFiNE](https://github.com/toeverything/AFFiNE) | 文档、白板及知识库工作空间 | TypeScript | 80,241 | +461⭐ | 5,982 | -34 |
| 15 | [XiaoYouChR/Ghost-Downloader-3](https://github.com/XiaoYouChR/Ghost-Downloader-3) | 桌面文件下载工具 | Python | 21,021 | +609⭐ | 1,407 | -55 |

---

## 重点项目点评

### [obra/superpowers](https://github.com/obra/superpowers) · 第 2，+825⭐

**让代理和维护者先就交付标准达成一致。** 它把需求澄清、计划、测试和审查拆成可复用技能。不同代理接手同一仓库时，流程可以把必须说明的边界和验证证据写下来。

有价值的验证不是看代理做没做完每张清单，而是看回归遗漏、返工与总交付时间是否变少。对改动较小的维护任务，宜只保留与风险相称的检查。

### [mjmirza/app-store-compliance](https://github.com/mjmirza/app-store-compliance) · 第 12，+717⭐

**把能预防的驳回移到提交前处理。** 这个项目把移动端上架常见问题变成检查项，解决的是版本发布中容易遗漏隐私信息、声明和材料的问题。

判断是否节省时间，可以对比几次发布的返工记录。它不是平台审核结果，涉及隐私声明时，应核对应用的实际行为以及当前适用的商店规则。

### [HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything) · 第 3，+617⭐

**让代理调用现有软件时有明确的输入和反馈。** 项目围绕命令行接口开展，适合将常用操作包装成能记录结果、能重复测试的调用，而不是反复识别界面。

决定能否长期使用的不是首次演示，而是软件升级后能否继续工作、失败是否明确，以及读取和修改能否分开。团队可从高频的只读任务验证维护成本。

### [toeverything/AFFiNE](https://github.com/toeverything/AFFiNE) · 第 14，+461⭐

**白板和文档放在一起，是否真能少写一份？** AFFiNE 将文档、白板与知识库整合在一起。对经常做设计评审的团队，潜在价值是让讨论图和结论进入同一份可检索的记录。

不必一开始就迁移所有文档。用一次真实评审观察能否归档决定、保留必要上下文并顺利导出，比星数更能反映替换现有工具是否划算。

---

## 生态观察

榜序不变，注意力仍在变化：公开列示项目里，CLI-Anything 的日增多了 56，CI/CD 可靠性工具和近期研究技能分别多了 38 和 37；昨日上升明显的上架检查工具则少了 190。同一批项目的星数变化适合提示值得进一步核查的方向，不足以解释采用率或增星原因。
