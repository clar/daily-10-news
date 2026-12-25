# AI 日报 · 2026-12-26

## 今日焦点

> **高频推理效率 · 企业智能体 · 内容许可经济 · 日本具身智能投入 · AI 监管**
>
> - **腾讯混元与蚂蚁 inclusionAI** 公布新一代 Flash 开放权重，强调单位任务成本和多模态能力。
> - **日本** 25 日通过 2027 财年政府预算草案，支持多模态基础模型与产业应用；Sakana AI 同日获选政府研发项目。
> - **Meta** 版权诉讼材料披露新闻内容许可年支出超过 1 亿美元，AI 产品如何分享内容价值再次成为焦点。
> - **印度** 就基于风险的 AI 监管征求意见，拟明确模型提供商、集成商和部署者的责任。
>
> 本期截至北京时间 12 月 26 日 05:00；圣诞期间新发消息较少，纳入前一日截点后发布的内容，以及明确标注原发布日期的值得关注补读。

---

## 热点速览

| # | 新闻标题 | 来源 | 重要度 |
|---|---------|------|--------|
| 1 | **腾讯 Hy4.1 flash 开放权重，220B 总参数、12B 激活参数，1M 上下文**（24 日正式发布） | [腾讯模型卡](https://huggingface.co/tencent/Hy4.1-flash) · [IT之家](https://www.ithome.com/1/046/799.htm) | ⭐⭐⭐⭐ |
| 2 | **蚂蚁 Ling-3.3-flash 开放权重，约 560B 总参数、25B 激活参数**（24 日上传，25 日模型卡） | [inclusionAI 模型卡](https://huggingface.co/inclusionAI/Ling-3.3-flash) | ⭐⭐⭐⭐ |
| 3 | **日本政府批准 2027 财年预算草案，AI、半导体及机器人获两个专项账户合计约 1.98 万亿日元支持额度** | [日本财务省](https://www.mof.go.jp/policy/budget/budger_workflow/budget/fy2027/seifuan2027/07.pdf) · [政府预算案](https://www.mof.go.jp/policy/budget/budger_workflow/budget/fy2027/seifuan2027/index.html) | ⭐⭐⭐⭐ |
| 4 | **Sakana AI 25 日获选日本 NEDO 2026—2028 财年具身智能基础模型研发项目** | [NEDO](https://www.nedo.go.jp/koubo/CD3_100447.html) · [公司公告](https://sakana.ai/nedo-sawara/) | ⭐⭐⭐⭐ |
| 5 | **印度电子和信息技术部发布 AI 监管征求意见文件，讨论高风险模型评估、权限和责任链**（24 日文件，25 日报道） | [MeitY 原文](https://www.meity.gov.in/static/uploads/2026/12/39be1989d4b9e7bbf5232c02ea4886ee.pdf) · [Indian Financial Express](https://www.financialexpress.com/life/technology-ai-rules-may-put-indian-model-adapters-on-the-hook-4419406/) | ⭐⭐⭐⭐ |
| 6 | **Meta 每年新闻内容 AI 许可支出据诉讼材料超过 1 亿美元**（23 日提交的文件，25 日报道） | [Business Insider](https://www.businessinsider.com/meta-paying-100-million-year-license-news-ai-court-filing-2026-12) | ⭐⭐⭐⭐ |
| 7 | **百度发布企业主动式助手小搭，并将工作流与秒哒应用开发结合；称百度搭子已服务逾 7,000 家企业**（23 日活动，25 日报道） | [TechNode](https://technode.com/2026/12/25/baidu-unveils-proactive-ai-assistant-as-its-enterprise-agent-platform-reaches-7000-companies/) | ⭐⭐⭐⭐ |
| 8 | **商汤 SenseNova-Decision-4B 推出 GGUF Q4 权重，供端侧多模态决策任务使用**（23 日原模型发布，24 日量化版本更新） | [商汤模型卡](https://huggingface.co/sensenova/SenseNova-Decision-4B-GGUF-Q4) | ⭐⭐⭐ |
| 9 | **日本国立信息学研究所与 Sakana AI 签署科研 AI 合作协议，围绕 LLM-jp 开展研发**（25 日） | [NII 公告](https://www.nii.ac.jp/news/release/2026/1225-1.html) | ⭐⭐⭐ |
| 10 | **Elephantech 完成 111 亿日元 F 轮融资，转向 AI 服务器设备和材料**（24 日公告；其中 27 亿为未来投资承诺） | [公司公告](https://elephantech.com/en/news/press_release_20261224/) | ⭐⭐⭐ |
| 11 | **Science 研究提示医疗聊天机器人在模拟多轮对话中可能放弃起初正确的安全建议**（24 日发表） | [Guardian](https://www.theguardian.com/science/2026/dec/24/doctors-ai-abandon-medical-advice-patients) · [研究摘要](https://www.lifescience.net/publications/2371425/abandonment-of-safe-medical-advice-by-large-langua/) | ⭐⭐⭐⭐ |
| 12 | **CNNIC 报告称截至 2026 年 9 月中国生成式 AI 用户 7.11 亿，约占人口 50.6%**（23 日报告，24 日报道） | [TechNode](https://technode.com/2026/12/24/more-than-half-of-chinas-population-now-uses-generative-ai/) | ⭐⭐⭐ |

---

## 深度点评

### 🏆 No.1 · Flash 模型竞赛转向高频任务的成本效率

**[腾讯模型卡](https://huggingface.co/tencent/Hy4.1-flash) · [腾讯发布报道](https://www.ithome.com/1/046/799.htm) · [蚂蚁模型卡](https://huggingface.co/inclusionAI/Ling-3.3-flash)**

腾讯混元 Hy4.1 flash 是采用混合专家架构的原生多模态模型，每次推理仅激活约 12B 参数，总参数约 220B，提供包括 INT4 在内的开放权重。此次重点并非单纯追求大参数，而是办公、编码与计算机操作场景中的速度和任务完成质量。腾讯公布的国内 API 标价仍是每百万输入 token 0.5 元、输出 2 元，缓存命中 0.02 元。

蚂蚁 inclusionAI 的 Ling-3.3-flash 模型卡披露总参数约 560B，每 token 激活约 25B，模型支持原生多模态输入。开发者披露的 Artificial Analysis Intelligence Index v5.1.1 得分为 41，高于同系列 3.2 的 30；具体比较仍需核对评测设置与第三方复现情况，不能把模型卡自报得分当作独立结果。

对实际开发者而言，激活参数减少计算开销，但总参数仍影响权重存储、推理集群和并发时的内存需求。衡量智能体成本不只看 API 单价，也要考虑完成同一任务需要的调用次数、上下文缓存、失败重试以及响应时间。

**点评：** 当大量真实工作由模型反复执行时，成功完成一项任务的总成本，可能比单一排行榜更能解释商业竞争力。

---

### 🚀 No.2 · 日本加大对基础模型与具身智能的长期投入

**[日本财务省预算材料](https://www.mof.go.jp/policy/budget/budger_workflow/budget/fy2027/seifuan2027/07.pdf) · [NEDO](https://www.nedo.go.jp/koubo/CD3_100447.html) · [Sakana AI 公告](https://sakana.ai/nedo-sawara/)**

日本 25 日公布的 2027 财年政府预算草案列出两项 AI、半导体与机器人相关专项安排：既有产业支持框架约 8,875 亿日元，新专项账户约 10,940 亿日元，涵盖研发、量产化及供应链建设等。金额口径包含部分多年期预算承诺，不能直接视为财年内已支付现金或全数用于 AI。草案尚需后续法定预算程序。

同日 NEDO 公布评审结果，从五项申请中选定 Sakana AI 为具身智能相关模型研发的实施方，计划覆盖 2026—2028 财年。Sakana AI 希望将 Sawara 系列语言模型与从现实数据学习物理规律的世界模型结合，用于产业和科研；这仍是研发计划，不是已经交付具备相关功能的成熟模型。

与此同时，NII 与 Sakana AI 在 25 日签署合作协议，计划提高日本开放基础模型与科学研究应用能力。其意义在于基础研究、模型开发和真实产业应用逐渐形成一条衔接更清楚的路线。

**点评：** 国家 AI 竞争的下一阶段，除了算力设施，还要把基础模型、真实世界数据和科研、制造业需求连接起来。公告投资计划与交付能力仍须分开衡量。

---

### 🔑 No.3 · Meta 内容许可支付透露 AI 搜索的经济账

**[Business Insider](https://www.businessinsider.com/meta-paying-100-million-year-license-news-ai-court-filing-2026-12) · [The Verge](https://www.theverge.com/ai-artificial-intelligence/1062683/meta-entrepreneur-lawsuit-unredacted-quotes)**

Entrepreneur Media 在 12 月 23 日的版权诉讼提交文件中披露了 Meta 新闻内容授权业务的若干支出细节。25 日媒体报道指出，公司负责许可业务的人员证词提到，新闻许可年度支出超过 1 亿美元；个别协议对即时内容访问以及历史内容训练授权采用分别定价。

诉讼材料还引用内部讨论，提及 AI 直接提供回答可能影响出版商流量。现有内容属于诉讼双方材料以及媒体对材料的转述，尚非法院作出的侵权或损害认定，不能根据这些材料断言 AI 单独造成某一出版商收入变动。

其商业意义是，训练所需历史内容与面向用户即时回答所需内容正在成为不同的采购市场。对媒体方，持续授权收入能否抵消广告和订阅入口受到的冲击，是值得关注的长期议题。

**点评：** 模型输出正在重新分配用户对原始内容的注意力，因此透明的许可、归属与收益机制将越来越重要。

---

### 🧭 No.4 · 印度提出 AI 责任链：不仅是原始模型厂商的问题

**[印度电子和信息技术部征求意见文件](https://www.meity.gov.in/static/uploads/2026/12/39be1989d4b9e7bbf5232c02ea4886ee.pdf) · [Financial Express](https://www.financialexpress.com/life/technology-ai-rules-may-put-indian-model-adapters-on-the-hook-4419406/)**

印度电子和信息技术部在 24 日发布的征求意见文件讨论如何在开发者、模型提供商、集成商、使用者等不同主体之间分配责任，提出包括高风险应用评估、AI 智能体授权管理以及适当的人类确认机制等选项。

这仍是政策讨论文件，而非已经生效的新合规义务。随着 AI 从提供文本建议转为在受托权限内执行任务，服务提供商是否使用其他公司的模型已不足以单独界定责任，部署环境、授权边界、日志和撤销机制也很重要。

对企业来说，一条清楚的责任链有望提升客户信任，但评估成本如果没有按风险和规模区分，也可能增加中小团队进入市场的难度。

**点评：** 企业智能体的部署将越来越需要产品权限设计与合规治理同步推进，而不是发布以后再补安全机制。

---

## 行业观察

圣诞期间，行业新消息集中在开放权重和效率优化、基础研究投资，以及企业产品如何真正融入工作。这些进展并不代表任何模型可以无条件达到其自报评测成绩，或任何资金计划已经形成收入。展望 2027 年，关注模型在真实任务中的成本、可靠性和自主部署选择，以及监管与内容许可机制对商业化的实际约束。
