# GitHub Trending 日报 · 2026-12-04

来源：[GitHub Trending 官方日榜](https://github.com/trending)，不限语言。上海时间 12 月 4 日约 04:59:33 查询（12 月 3 日约 20:59:33 UTC），距 05:00 截稿约 27 秒。官方未标明页面刷新时刻；“今日新增”不是上海时间零点以来的净增。

## 今日焦点

> **网页提取 · 设计协作 · 交付可靠性 · 应用扩展**
>
> - `firecrawl/firecrawl` 第 6，+969⭐，较上期多 127，也是本期列示项目中日增最高的。
> - `google-labs-code/stitch-skills` 第 11，+493⭐，较上期多 94。
> - `Tracer-Cloud/opensre` 第 13，+366⭐，较上期多 63。
> - `cursor/plugins` 第 5，+287⭐，较上期多 55。

## 今日热榜总览

前 15 名与 12 月 3 日快照的成员、榜序一致。末列比较两个快照所显示的“今日新增”，不是总星数差。第 1 名仅保留原始名次。

| 排名 | 仓库 | 描述 | 语言 | 总星数 | 今日新增⭐ | Forks | 今日新增较上期 |
|---|---|---|---|---|---|---|---|
| 1 | 不列名 | 仅保留官方名次 | — | — | — | — | — |
| 2 | [obra/superpowers](https://github.com/obra/superpowers) | 编程代理工程流程 | Shell | 332,077 | +906⭐ | 29,707 | -69 |
| 3 | [HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything) | 现有软件的命令行接口 | Python | 70,383 | +588⭐ | 6,604 | +10 |
| 4 | [jingyaogong/minimind](https://github.com/jingyaogong/minimind) | 小模型训练教学 | Python | 75,219 | +512⭐ | 9,964 | -45 |
| 5 | [cursor/plugins](https://github.com/cursor/plugins) | Cursor 插件规范 | TypeScript | 21,312 | +287⭐ | 2,526 | +55 |
| 6 | [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) | 网页检索与信息提取 | TypeScript | 216,060 | +969⭐ | 11,524 | +127 |
| 7 | [nginx/nginx](https://github.com/nginx/nginx) | Web 服务器和反向代理 | C | 34,331 | +119⭐ | 8,692 | -11 |
| 8 | [openvinotoolkit/openvino](https://github.com/openvinotoolkit/openvino) | 模型推理优化与部署 | C++ | 13,709 | +128⭐ | 4,049 | -29 |
| 9 | [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design) | 独立 HTML 和 SVG 图解 | HTML | 78,424 | +761⭐ | 5,452 | -46 |
| 10 | [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) | 汇总近期公开讨论 | Python | 80,081 | +687⭐ | 7,373 | -4 |
| 11 | [google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills) | 配合 Stitch MCP 的设计技能 | TypeScript | 16,032 | +493⭐ | 1,846 | +94 |
| 12 | [mjmirza/app-store-compliance](https://github.com/mjmirza/app-store-compliance) | 移动应用提交前检查 | Shell | 10,880 | +399⭐ | 885 | +4 |
| 13 | [Tracer-Cloud/opensre](https://github.com/Tracer-Cloud/opensre) | CI/CD 可靠性代理 | Python | 17,923 | +366⭐ | 2,415 | +63 |
| 14 | [toeverything/AFFiNE](https://github.com/toeverything/AFFiNE) | 文档与白板工作空间 | TypeScript | 82,031 | +448⭐ | 6,151 | -18 |
| 15 | [XiaoYouChR/Ghost-Downloader-3](https://github.com/XiaoYouChR/Ghost-Downloader-3) | 桌面下载工具 | Python | 24,132 | +834⭐ | 1,700 | +63 |

## 重点项目点评

### [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) · 第 6，+969⭐

**让自动化研究知道哪一页没有读完整。** Firecrawl 集合网页搜索、抓取与结构化提取。它适合给研究工具提供源材料，但提取后的统一格式容易掩盖源站的差异，比如正文分段、表格漏读或日期歧义。

对每天更新的简报，更重要的是把可核实的原文和只读到的摘要分开，保留原链接和取数时间。这样即使某次网页更新，也有线索可追查结论为什么变了。

### [google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills) · 第 11，+493⭐

**跨工具复用设计流程，关键在交接。** 仓库把设计技能提供给不同代理客户端，并通过 Stitch MCP 对接服务。团队不必为了共享个别设计能力先统一编辑器，但仍需核对各端支持范围。

评审可用同一个小页面比较两端对布局约束、可访问性要求和改动说明的保留情况。输出可检查、设计约束不走样，比支持名单的长短更重要。

### [Tracer-Cloud/opensre](https://github.com/Tracer-Cloud/opensre) · 第 13，+366⭐

**先缩短定位失败的时间，再考虑自动修复。** 项目面向持续集成与交付的可靠性工作。对多仓库团队，第一步可以只是把出错阶段、相关日志和最近改动整理清楚，减少人工来回翻找。

试用时可统计误报、定位耗时与建议被采纳的比例。发布系统有状态变化时，报告问题和执行变更应该分开，先验证前者的准确性。

### [cursor/plugins](https://github.com/cursor/plugins) · 第 5，+287⭐

**官方示例的价值是给团队一个可重复的配置起点。** 仓库提供插件规范及官方插件，便于观察扩展怎样组织与维护。对已有代理环境的小团队，可以先检验共享配置是否真的减少重复设置。

判断长期成本还要看更新是否可控、权限是否清楚，以及移除扩展后是否影响已有工作。插件数和星数都不能替代这些检查。

## 生态观察

在榜序不变的情况下，网页提取、跨工具设计、持续交付诊断的页面日增分别多了 127、94 和 63，工程流程工具则少了 69。这一快照里，三类增长都指向现有工作中可单独改进的环节，但不能从增星推断团队已经规模化采用。
