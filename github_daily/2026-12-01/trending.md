# GitHub Trending 日报 · 2026-12-01

来源：[GitHub Trending 官方日榜](https://github.com/trending)（不限语言），上海时间 12 月 1 日约 05:03 查询，略晚于 05:00 截稿线。官方未标明页面刷新时间。“今日新增”沿用官方页面口径，不等于上海时间零点以来的净增。

## 今日焦点

> **小模型训练 · 跨客户端设计 · 近期研究 · 网页数据**
>
> - `jingyaogong/minimind` 第 4，+683⭐，较上期多 328，列示项目中升幅最大。
> - `google-labs-code/stitch-skills` 第 11，+571⭐，较上期多 242。
> - `mvanhorn/last30days-skill` 第 10，+768⭐，较上期多 212。
> - `firecrawl/firecrawl` 第 6，+796⭐，仍是榜上受到较多关注的网页数据工具。

---

## 今日热榜总览

前 15 名均为续榜，官方名次与 11 月 30 日快照一致。表的末列比较两次页面显示的“今日新增”，不是两个快照的总星数差；第 1 名仅保留名次。

| 排名 | 仓库 | 描述 | 语言 | 总星数 | 今日新增⭐ | Forks | 今日新增较上期 |
|------|------|------|------|--------|-----------|-------|----------------|
| 1 | 不列名 | 保留官方名次 | 不披露 | 不披露 | 不披露 | 不披露 | 不披露 |
| 2 | [obra/superpowers](https://github.com/obra/superpowers) | 编程代理的工程流程与技能 | Shell | 330,654 | +910⭐ | 29,472 | +85 |
| 3 | [HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything) | 为已有软件提供命令行接口 | Python | 68,735 | +724⭐ | 6,415 | +107 |
| 4 | [jingyaogong/minimind](https://github.com/jingyaogong/minimind) | 小语言模型训练教学 | Python | 73,616 | +683⭐ | 9,734 | +328 |
| 5 | [cursor/plugins](https://github.com/cursor/plugins) | Cursor 插件规范及官方插件 | TypeScript | 20,587 | +249⭐ | 2,423 | +72 |
| 6 | [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) | 网页检索与结构化提取 | TypeScript | 213,654 | +796⭐ | 11,359 | +139 |
| 7 | [nginx/nginx](https://github.com/nginx/nginx) | 开源 Web 服务器及反向代理 | C | 33,995 | +145⭐ | 8,633 | +49 |
| 8 | [openvinotoolkit/openvino](https://github.com/openvinotoolkit/openvino) | 模型推理优化与部署 | C++ | 13,279 | +144⭐ | 3,962 | +44 |
| 9 | [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design) | 独立 HTML 和 SVG 图解 | HTML | 76,114 | +685⭐ | 5,258 | +153 |
| 10 | [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) | 汇集多平台近期公开讨论 | Python | 78,116 | +768⭐ | 7,023 | +212 |
| 11 | [google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills) | 与 Stitch MCP 配合的设计技能 | TypeScript | 14,802 | +571⭐ | 1,771 | +242 |
| 12 | [mjmirza/app-store-compliance](https://github.com/mjmirza/app-store-compliance) | 移动应用上架前检查 | Shell | 9,687 | +539⭐ | 803 | -178 |
| 13 | [Tracer-Cloud/opensre](https://github.com/Tracer-Cloud/opensre) | 面向 CI/CD 可靠性的代理 | Python | 16,975 | +319⭐ | 2,306 | +11 |
| 14 | [toeverything/AFFiNE](https://github.com/toeverything/AFFiNE) | 文档、白板和知识库工作空间 | TypeScript | 80,781 | +535⭐ | 6,032 | +74 |
| 15 | [XiaoYouChR/Ghost-Downloader-3](https://github.com/XiaoYouChR/Ghost-Downloader-3) | 桌面文件下载工具 | Python | 21,888 | +815⭐ | 1,511 | +206 |

---

## 重点项目点评

### [jingyaogong/minimind](https://github.com/jingyaogong/minimind) · 第 4，+683⭐

**小模型让训练过程变成可以反复试验的东西。** MiniMind 以小参数量模型演示从零训练。它的价值不是和通用大模型比效果，而是让学习者把数据、训练曲线和生成结果联系起来。

比起一开始就跑完整教程，更有信息量的实验是固定测试题，只改一种训练数据，然后看输出变化能否复现。榜上日增回升表明关注增加，不能据此判定学习效果。

### [google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills) · 第 11，+571⭐

**同一套设计约束能不能跨编辑器保留下来？** 这个仓库将设计相关技能组织成可供不同代理客户端使用的形式，并通过 Stitch MCP 对接设计服务。对工具混用的团队，吸引力在于尽量减少每个客户端各维护一套说明。

试用时，可以让两个客户端处理同一个小页面，核对布局约束、交接文件和修改要求是否都能保留下来。技能能安装不代表产物能互换，应该把两件事分开验证。

### [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) · 第 10，+768⭐

**跨平台检索最适合发现遗漏的线索。** 这个技能收集近期公开讨论并合并为摘要。它在资料工作流里适合先圈出议题，再让研究者回到原始材料确认时间和细节。

多个平台转述同一条消息时，应视作同一来源，而不是多个独立证据。评估时可以抽查摘要的每个主要判断能否对应到原文，尤其留意回顾帖被误当成新消息。

### [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) · 第 6，+796⭐

**有统一的网页入口之后，仍要处理信息缺失。** Firecrawl 将网页发现、抓取及结构化提取集中在一个接口。和近期研究技能相比，它偏原始材料的供给，而不是证据权重的判断。

上线前可抽样比较提取结果与源页，看看表格、日期和正文有没有漏。最需要处理的不是明显报错，而是返回了看似完整、实际上只有部分内容的结果。

---

## 生态观察

列示的 14 个项目中，有 13 个页面日增高于上期，应用上架检查工具是唯一例外，少了 178。增幅较大的项目分别落在模型训练、设计协作和研究整理，说明这张快照的关注变化不局限于编程代理。单次星数变化不能证明增星原因，也不代表软件采用率。
