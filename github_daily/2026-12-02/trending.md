# GitHub Trending 日报 · 2026-12-02

来源：[GitHub Trending 官方日榜](https://github.com/trending)，不限语言。上海时间约 05:02 查询，比 05:00 截稿线晚约两分钟；官方未标明页面刷新时间。“今日新增”沿用官方口径，不等于上海时间自然日净增。

## 今日焦点

> **工程验证 · 图解设计 · 网页提取 · 应用发布**
>
> - `obra/superpowers` 第 2，+1,020⭐，比上期多 110。
> - `cathrynlavery/diagram-design` 第 9，+893⭐，比上期多 208，是列示项目中升幅最大的。
> - `firecrawl/firecrawl` 第 6，+814⭐，比上期多 18。
> - `mjmirza/app-store-compliance` 第 12，+569⭐，总星数首次在本日报快照突破一万。

---

## 今日热榜总览

前 15 名均续榜，名次与 12 月 1 日快照一致。末列比较两次页面所示的“今日新增”，不是总星数变化。略去一项，保留原榜名次。

| 排名 | 仓库 | 描述 | 语言 | 总星数 | 今日新增⭐ | Forks | 今日新增较上期 |
|---|---|---|---|---|---|---|---|
| 2 | [obra/superpowers](https://github.com/obra/superpowers) | 编程代理的工程流程与技能 | Shell | 331,568 | +1,020⭐ | 29,573 | +110 |
| 3 | [HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything) | 为已有软件提供命令行接口 | Python | 69,321 | +617⭐ | 6,501 | -107 |
| 4 | [jingyaogong/minimind](https://github.com/jingyaogong/minimind) | 小模型训练教学 | Python | 74,211 | +696⭐ | 9,842 | +13 |
| 5 | [cursor/plugins](https://github.com/cursor/plugins) | Cursor 官方插件与插件规范 | TypeScript | 20,807 | +231⭐ | 2,464 | -18 |
| 6 | [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) | 网页检索与结构化提取 | TypeScript | 214,343 | +814⭐ | 11,408 | +18 |
| 7 | [nginx/nginx](https://github.com/nginx/nginx) | 开源 Web 服务器及反向代理 | C | 34,123 | +145⭐ | 8,676 | 0 |
| 8 | [openvinotoolkit/openvino](https://github.com/openvinotoolkit/openvino) | 模型推理优化与部署 | C++ | 13,436 | +165⭐ | 4,011 | +21 |
| 9 | [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design) | 生成独立 HTML 和 SVG 图解 | HTML | 77,030 | +893⭐ | 5,367 | +208 |
| 10 | [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) | 汇总多平台近期公开讨论 | Python | 78,805 | +754⭐ | 7,125 | -14 |
| 11 | [google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills) | 与 Stitch MCP 配合的设计技能 | TypeScript | 15,201 | +468⭐ | 1,819 | -103 |
| 12 | [mjmirza/app-store-compliance](https://github.com/mjmirza/app-store-compliance) | 移动应用商店提交前检查 | Shell | 10,119 | +569⭐ | 849 | +30 |
| 13 | [Tracer-Cloud/opensre](https://github.com/Tracer-Cloud/opensre) | 面向 CI/CD 可靠性的代理 | Python | 17,257 | +316⭐ | 2,367 | -3 |
| 14 | [toeverything/AFFiNE](https://github.com/toeverything/AFFiNE) | 文档、白板和知识库工作空间 | TypeScript | 81,203 | +489⭐ | 6,097 | -46 |
| 15 | [XiaoYouChR/Ghost-Downloader-3](https://github.com/XiaoYouChR/Ghost-Downloader-3) | 桌面文件下载工具 | Python | 22,602 | +826⭐ | 1,583 | +11 |

---

## 重点项目点评

### [obra/superpowers](https://github.com/obra/superpowers) · 第 2，+1,020⭐

**让代理知道交付要拿出什么证据。** 它把规划、测试和审查整理成可复用技能。对多代理共用同一仓库的团队，最有价值的是让不同任务用一致口径报告验证结果。

从返工最多的一种改动入手，比较引入前后的漏测率和总耗时。流程变长不等于交付变好，简单修补也不必照搬大改动的做法。

### [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design) · 第 9，+893⭐

**图解可以成为能独立审阅的交付物。** 项目为编码代理提供生成独立 HTML 和 SVG 图解的技能。独立文件更便于随文档留版本、在浏览器查看，也便于核对改动。

用一次真实交接检验：读者能否只看图说清依赖和异常路径，图中关系能否回到实现逐条确认。

### [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) · 第 6，+814⭐

**先解决资料缺失，再讨论答案质量。** Firecrawl 将网页搜索、抓取与结构化提取集中到一个接口；它与同榜汇总近期讨论的 last30days-skill 分工不同。

如果用于简报，最好抽查日期、正文和表格有没有漏，并保留原链接。最棘手的不是报错，而是返回结果看似完整、实际漏掉了能改变结论的段落。

### [mjmirza/app-store-compliance](https://github.com/mjmirza/app-store-compliance) · 第 12，+569⭐

**把常见驳回项提前到提交前处理。** 这是移动应用商店的发布指南和检查工具，把容易遗漏的声明和审核关注点整理成清单。

通用清单不能替应用判断合规，也不能保证通过审核。可把实际驳回记录纳入内部核对项，并用平台当前规则交叉验证。总星数过万是关注度节点，不是准确性背书。

---

## 生态观察

前 15 名保持原序，列示项目里，图解设计和工程流程的日增分别回升 208 和 110；CLI-Anything 与 Stitch Skills 则分别减少 107 和 103。更值得关注的是项目解决了哪个具体环节，而不是一日星数指向何种长期趋势。
