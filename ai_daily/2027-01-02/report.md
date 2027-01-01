# AI 日报 · 2027-01-02

## 今日焦点

> **科研专用模型 · 长期资本 · AI责任治理 · 评测可靠性**
>
> - **Apodex Flash 1.0 开放 API** 1月1日宣布面向科学研究的新模型，2000亿总参数、约70亿激活参数。
> - **全球主权投资机构2026年科技投资达623亿美元** 包括AI相关投资，约占全年部署资本的五分之一。
> - **纽约州 RAISE Act 正式生效** 前沿开发者须在72小时内报告重大安全事件。
> - **GeneralBench 关注模型泛化中的意外失败** 新研究以81项评测检验常规排行榜之外的可靠性。

---

## 热点速览

| # | 新闻标题 | 来源 | 重要度 |
|---|---------|------|--------|
| 1 | Apodex Flash 1.0于1月1日宣布面向科学研究开放API，2000亿总参数、约70亿激活 | [公司公告](https://www.prnewswire.com/news-releases/introducing-apodex-flash-1-0--the-first-foundation-model-of-2027--born-in-silicon-valley-and-built-for-scientific-discovery-302977212.html) | ⭐⭐⭐⭐ |
| 2 | Global SWF 1月1日年度报告：2026年政府投资机构科技投资（含AI）达623亿美元 | [路透社](https://www.reuters.com/world/china/sovereign-funds-cut-us-investments-asia-ai-attract-more-capital-2027-01-01/) | ⭐⭐⭐⭐ |
| 3 | 纽约州RAISE Act于当地1月1日生效，要求前沿开发者登记、披露及及时报告事故 | [路透社](https://www.reuters.com/legal/litigation/new-yorks-ai-safety-law-takes-effect-requiring-developers-report-critical-2027-01-01/) | ⭐⭐⭐⭐ |
| 4 | 美国拟任众议长 Jeffries 1月1日接受专访，主张放缓乃至暂停先进AI模型开发 | [金融时报专访](https://www.ft.com/content/9d9681ef-65b3-48aa-8d2e-a9081c545b38) | ⭐⭐⭐⭐ |
| 5 | 美国对华先进芯片出口限制法案进程：1月1日报道预计无签署生效，具体执行仍待确认 | [路透社](https://www.reuters.com/legal/government/us-chip-curbs-china-set-become-law-risking-renewed-trade-tensions-2027-01-01/) | ⭐⭐⭐⭐ |
| 6 | OpenAI数学研究仓库北京时间1月1日更新，新增四组研究手稿及部分Lean形式化材料，未经独立评审 | [官方更新记录](https://github.com/openai/math/blob/main/history.md#december-31-2026)、[合并记录](https://github.com/openai/math/pull/12) | ⭐⭐⭐⭐ |
| 7 | GeneralBench新预印本覆盖81项评测，提出衡量泛化意外程度；北京时间1月1日提交 | [arXiv](https://arxiv.org/abs/2612.51058) | ⭐⭐⭐⭐ |
| 8 | EasyMem新预印本探索较小语言模型的长期记忆，作者称十组配置均优于原始对话检索；北京时间12月31日晚提交、1月1日公告 | [arXiv](https://arxiv.org/abs/2612.50633) | ⭐⭐⭐ |
| 9 | 艾奥瓦州法院第27章司法AI工具规则于当地1月1日施行 | [州司法部门](https://www.iowacourts.gov/announcements/in-the-matter-of-adopting-chapter-27-of-the-iowa-court-rules-judicial-use-of-artificial-intelligenc) | ⭐⭐⭐ |
| 10 | SLMCoach小模型推理研究1月1日公告，作者报告峰值GPU显存降低51.5%；原稿12月30日UTC提交 | [arXiv](https://arxiv.org/abs/2612.49216) | ⭐⭐⭐ |
| 11 | 人与AI集体知识可靠性研究提出统计框架，指出错误分布亦影响集体正确性；北京时间1月1日提交 | [arXiv](https://arxiv.org/abs/2612.51111) | ⭐⭐⭐ |

观察截点为北京时间2027年1月2日05:00，覆盖过去24小时新闻、当地1月1日正式生效事项和新近公告的研究。历史公告的后续报道已明确注明原始日期；厂商及预印本测试结果并非独立复现结论。

---

## 深度点评

### 🏆 No.1 · Apodex Flash 1.0：科研型AI能否让验证走在生成前面？

**[Apodex 1月1日发布公告](https://www.prnewswire.com/news-releases/introducing-apodex-flash-1-0--the-first-foundation-model-of-2027--born-in-silicon-valley-and-built-for-scientific-discovery-302977212.html)**

Apodex宣布提供Flash 1.0 API。该模型采用混合专家架构，总参数2000亿，每个词元激活约70亿。在发布前的初步评测中，厂商公布尚未进行强化学习的版本在Artificial Analysis Intelligence Index上取得31分，并计划本月公开技术报告及完整评测。

公司重点面向科学与工程研究：模型需协助梳理文献、检查假设与复现计算结果，而不是仅给出流畅的解释。公司公布的API价格为每百万未缓存输入词元0.15美元、输出词元0.60美元。

单项综合指标无法证明实际科研贡献，尤其是模型在资料不完整及实验结果相互矛盾时能否主动判断证据质量。后续仍需查看完整评测、独立复现和具体任务的准确率。

**点评：** 科研助手的价值不在于输出多少新假设，而在于能把多少假设变成可检验、可复现的工作。

---

### 🚀 No.2 · 主权资本年度数据：AI不只有风险投资

**[路透社：Global SWF年度报告](https://www.reuters.com/world/china/sovereign-funds-cut-us-investments-asia-ai-attract-more-capital-2027-01-01/)**

1月1日发布的Global SWF年度报告显示，2026年全球政府投资机构在科技领域部署资本623亿美元，其中包括AI相关项目，约占全年部署资本的五分之一；主权财富基金总资产首次超过17万亿美元。

科技投资并不等于纯AI投资，资产管理规模也不等同于实际投资金额。报告反映出国家背景的长期资本加强配置科技领域，同时投资地理方向发生变化。

值得关注的是，数据中心、基础设施与软件公司的资金期限和回报周期并不相同。资本规模增长无法确保每个项目都有经济价值，后续应观察具体资本用途、利用率和项目现金流。

**点评：** AI资本竞争正在超越创业融资，长期机构资金如何控制回报周期值得关注。

---

### ⚖️ No.3 · RAISE Act已经生效，联邦政策讨论同步升温

**[路透社：纽约州RAISE Act正式生效](https://www.reuters.com/legal/litigation/new-yorks-ai-safety-law-takes-effect-requiring-developers-report-critical-2027-01-01/) · [金融时报：Jeffries专访](https://www.ft.com/content/9d9681ef-65b3-48aa-8d2e-a9081c545b38)**

纽约州1月1日开始执行RAISE Act。适用的前沿AI开发者必须登记、在发布新模型或重大变化版本时提供透明度报告，并在72小时内报告重大安全事件，由州有关监管机构接收资料。

同日，美国拟任众议长Jeffries接受《金融时报》访问时建议暂缓先进AI模型的发展。州级法律已生效，但联邦层面的政策建议并不等于全国禁令，两者处在不同的法律阶段。

对供应商而言，模型发布流程和事后责任正在受到更细化的要求。值得跟踪州监管机构如何落实报告制度，以及新一届国会的具体文本、立法听证与表决，而非把政界表态当作现行法律。

**点评：** 行业治理正从原则宣言转向可检查的制度与期限。

---

### 🔬 No.4 · 81项评测之后，模型泛化能力仍有多少盲点？

**[GeneralBench：Fighting Goodhart's Law](https://arxiv.org/abs/2612.51058) · [EasyMem：较小语言模型长期记忆](https://arxiv.org/abs/2612.50633)**

GeneralBench预印本提出一个衡量模型表现是否超出或低于人们根据现有评测所形成预期的新指标，并使用81项多样化评测比较五类AI系统。作者还构建了专门关注意外失败的SurpriseBench，前沿模型在其中所选难题上的分数最高不超过22%。

另一项EasyMem预印本考察小型模型的对话记忆问题。作者尝试把历史原文存储与确定性逻辑交给常规模块，减少小模型在复杂记忆规划中可能产生的误差，报告在十组设置中较原始对话检索提升2.2至13.2个百分点。

这些研究共享一个值得重视的现象：更强的单轮生成性能并不保证复杂的系统整体可靠性。两项仍为预印本，适用范围、基线公平性与真实产品迁移效果需要进一步验证。

**点评：** 评测应回答模型在陌生条件下是否可信，而非只给排行榜增加一个分数。

---

### 💡 No.5 · OpenAI公开数学手稿：生成不是证明完成

**[OpenAI数学研究仓库更新记录](https://github.com/openai/math/blob/main/history.md#december-31-2026) · [官方合并记录](https://github.com/openai/math/pull/12)**

北京时间1月1日早间，OpenAI在公开仓库中添加四组由未公布的内部模型写作的数学研究手稿，并附上部分Lean形式化材料。研究涉及流体方程、广义相对论、牛顿多体动力学与数论等基础科学问题。

仓库说明明确这些材料处于不同验证阶段，部分结论没有配套形式证明，原始研究输出也可能存在问题。因此，公开研究成果不是已获学术界承认的定理，更不是重大数学难题已经最终解决的证据。

值得追踪的是证明检查覆盖面、独立数学家的审查以及后续更正，而不仅是手稿数量。对于长周期科研任务，开放核查尤其重要。

**点评：** AI数学能力的进步需要独立验证来衡量；加快写作与真正证明之间仍有实质距离。

## 行业观察

新年首日的产业信号呈现出资本、应用和安全治理的多维竞争。科研专用模型与小模型长期记忆研究显示，模型规模之外，验证能力和系统设计正在成为关键方向；与此同时，投资机构与大型企业仍在为基础设施部署资本，跨境芯片政策和州级监管要求则逐渐影响经营条件。将模型指标、科研主张和实际产出分别核实，比简单比较模型大小或融资标题更有价值。
