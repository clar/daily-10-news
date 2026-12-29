# AI 行业日报 · 2026-12-30

## 今日焦点

> **国产算力交付 · 具身智能融资 · 智能体评测 · AI 治理**
>
> - **摩尔线程正式发布新一代 GPU** 旗舰 S6000、推理 T1000 与十万卡级集群方案亮相；公司公告明确新品尚未形成销售收入。
> - **蚂蚁灵波完成 60 亿元 A 轮融资** 20 余家机构参与，资金投向具身基础模型和商业化。
> - **上海发布“模塑申城”新方案** 到 2028 年推动 2 万台具身智能机器人实景应用，重点领域智能体应用普及率目标 85%。
> - **智能体经营能力有待提高** SimMarketBench 对 11 款模型进行 6,600 局模拟实验，综合得分全部为负；英国 FCA 发布个人智能体金融授权调查和提醒。

---

## 热点速览

| # | 新闻标题 | 来源 | 重要度 |
|---|---------|------|--------|
| 1 | 摩尔线程 MUSA 大会正式发布 S6000、T1000 及集群方案（12月29日） | [公司公告](https://vip.stock.finance.sina.com.cn/corp/view/vCB_AllBulletinDetail.php?CompanyCode=82620734&gather=1&id=12788744) · [财新](https://www.caixin.com/2026-12-29/102520082.html) | ⭐⭐⭐⭐ |
| 2 | 上海发布“模塑申城”实施方案，提出2028年产业规模超8500亿元目标（12月29日公开） | [上海市政府](https://www.shanghai.gov.cn/nw12344/20261229/05b8f85283d14f2388db7a39b6034ad9.html) | ⭐⭐⭐⭐ |
| 3 | 蚂蚁灵波科技完成60亿元A轮融资（12月29日） | [澎湃新闻](https://m.thepaper.cn/newsDetail_forward_34806506) · [新京报](https://www.bjnews.com.cn/detail/1798513550129409.html) | ⭐⭐⭐⭐ |
| 4 | TalkingData 公布 SimMarketBench 经营决策实验，11款模型均未取得正综合得分（12月29日报道） | [实验榜单与方法](https://github.com/TalkingData/SimMarketBench/blob/main/experiments/program/README.md) | ⭐⭐⭐⭐ |
| 5 | 美国众议院能源与商业委员会拟于2027年2月9日举行AI公司负责人听证会（12月29日宣布） | [委员会公告](https://democrats-energycommerce.house.gov/media/press-releases/pallone-announces-february-9-hearing-ai-ceos) | ⭐⭐⭐⭐ |
| 6 | 英国 FCA：受访英国成年人中12%愿意在假设小额投资情景下授权AI智能体直接执行（12月29日调查） | [FCA](https://www.fca.org.uk/news/press-releases/fca-urges-consumers-stay-control-ai-agents-invest-their-behalf) | ⭐⭐⭐⭐ |
| 7 | 智元发布具身机器人 NORA 概念版，计划2027年推出商业版（12月29日） | [澎湃新闻](https://www.thepaper.cn/newsDetail_forward_34811819) | ⭐⭐⭐ |
| 8 | 智平方发布 AlphaBrain 2.0 技术报告，探索小时级任务记忆及端侧控制（12月29日） | [界面新闻](https://m.jiemian.com/article/15500292.html) · [PChome](https://www.pchome.tech/article/news/zhipingfang-alphabrain-2-robot-memory) | ⭐⭐⭐ |
| 9 | 百望股份发布27B级财税模型 TaxMind，与宝应县启动合作（12月28日活动、29日报道） | [上海证券报](https://finance.eastmoney.com/a/202612293966739758.html) | ⭐⭐⭐ |
| 10 | Waymo 获宾夕法尼亚州部分地区无安全员驾驶认证（12月28日公告、29日后续报道） | [州交通部门](https://www.pa.gov/agencies/penndot/news-and-media/newsroom/statewide/2026/waymo-meets-legal-requirements-under-act-130-to-operate-driverless-vehicles-first-application-approved-in-select-municipalities) | ⭐⭐⭐⭐ |
| 11 | AWS 发布模型生命周期工程指南，强调在生产系统中预先规划模型换代（12月28日） | [AWS 官方博客](https://aws.amazon.com/blogs/machine-learning/design-for-fast-changing-models-managing-foundation-model-end-of-life-on-amazon-bedrock/) | ⭐⭐⭐ |

---

## 深度点评

### 🏆 No.1 · 摩尔线程从型号预告进入产品发布，规模化交付仍是关键

**[上市公司公告](https://vip.stock.finance.sina.com.cn/corp/view/vCB_AllBulletinDetail.php?CompanyCode=82620734&gather=1&id=12788744) · [经济参考报](https://www.jjckb.cn/20261229/84c88cb7b0da4a4aa091f7db34e1ae8d/c.html) · [财新](https://www.caixin.com/2026-12-29/102520082.html)**

继昨日的拟发布公告之后，12月29日举办的 MUSA 开发者大会正式展示 S6000 训练与推理 GPU、T1000 推理 GPU、256 颗 GPU 的超节点 C256，以及可扩展至十万卡的集群方案。按公司发布会披露的同代比较，S6000 的 AI 算力、显存带宽分别为 S5000 的3倍和2.7倍，16卡服务器训练性能称为前代5倍。尚无独立复测支持将这些比较推广到所有负载。

集群产品的价值不仅由单卡峰值决定。大模型训练需要通信网络、软件适配、容错和运维协同；推理服务则更关心单位成本、延迟、吞吐和可用性。产品线分别覆盖训练、推理和终端，是从卖芯片向系统服务延伸的尝试。

尤其需要区分技术方案和商业事实：公司公告明确新品还处于客户技术对接和需求沟通阶段，尚未形成销售收入；十万卡方案也尚待商业化验证。不能把方案的设计容量当成已建机房或合同订单。

**点评：** 国产 GPU 竞争进入硬件、软件和规模化交付共同验证的阶段。能够交付、持续运行并满足实际成本指标，才是下一步评价的依据。

---

### 🚀 No.2 · 机器人通用大脑获大额融资，商业化开始分工

**[蚂蚁灵波融资报道](https://m.thepaper.cn/newsDetail_forward_34806506) · [智元 NORA 发布报道](https://www.thepaper.cn/newsDetail_forward_34811819) · [界面新闻：AlphaBrain 2.0](https://m.jiemian.com/article/15500292.html)**

蚂蚁灵波于12月29日宣布完成60亿元人民币 A 轮融资，超过20家产业与财务投资机构参与，蚂蚁集团继续参投。公司成立于2024年12月，主要开发具身基础模型，并通过与机器人本体厂商及集成商合作，把模型用于上下料、物流分拣等任务。

同日，智元展示身高174厘米、重49公斤、共103个自由度的 NORA 概念机器人，主要面向文娱和零售，与以工作站产能为目标的工业场景不同。商业版预计2027年推出，价格和实际规模尚未披露。智平方也公布 AlphaBrain 2.0 技术报告，强调长时间任务记忆和本地控制；报道中的仿真分数不等同于真实生产性能，代码及权重的实际可用状态仍需核查。

这些进展共同反映一条产业路径：基础模型研发、硬件本体和行业现场交付可能由不同企业承担。融资额和展示动作都不能保证长期盈利，仍需验证客户留存、设备运行时长、维护成本与稳定性。

**点评：** 具身智能需要比语言模型更紧密的软硬件验证。通用大脑能否通过多个本体重复交付，决定其商业规模能否跨越单点试验。

---

### 🥉 No.3 · 上海“模塑申城”2.0：把政策目标转向实际应用

**[实施方案全文](https://www.shanghai.gov.cn/nw12344/20261229/05b8f85283d14f2388db7a39b6034ad9.html) · [市政府解读](https://www.shanghai.gov.cn/wzjd/20261229/64ffb7e418e64ab888e4de1234fb1db2.html)**

上海市政府办公厅公开12月14日印发的智能经济实施方案。到2028年，规划重点领域智能体应用普及率达85%、推动2万台具身机器人进入实景、培育100个以上代表性智能原生产品以及3000家以上人工智能相关创新企业，带动人工智能产业规模超过8500亿元。数字均为政策目标，不是当前完成值。

方案落点既包括算力、模型、语料，也涵盖组织智能、科研验证、产业场景、中试基地与应用服务商。逐区开放场景和提供验证基础设施，有可能降低企业从演示到商业运行的试错成本；实际效果仍需看项目招采、应用评价、资金来源及使用率。

与单纯衡量模型在排行榜上的得分相比，地方政府将应用渗透率和实景设备纳入目标，有利于形成需求端评估。未来落实过程应清楚区分设备装机、活跃使用和产生经济价值的不同指标。

**点评：** AI 产业规划越来越需要交付侧指标。重点不只是建成算力，还要让算力真正产生可持续的业务产出。

---

### 🔬 No.4 · SimMarketBench：懂得商业常识不意味着能持续经营

**[TalkingData 实验原始榜单](https://github.com/TalkingData/SimMarketBench/blob/main/experiments/program/README.md) · [公开报道](https://aitntnews.com/newDetail.html?newId=32638)**

TalkingData 近日公布基于动态市场的模拟经营实验。11款模型分别针对20道题生成程序，在每道题的30个模拟市场分别运行，共安排6,600局、6,580局有效，20局无效按最低分计入。排名前三分别为 GPT-6.3 Astra（-2.342）、MiniMax M4（-10.860）、Seed Evolving（-12.145）；11款参评模型的平均综合分数全部低于零。

任务相较固定问答增加了市场反馈和长期约束，需要经营决策在多个阶段自洽。该实验提供题目、策略程序和逐局结果，便于复核。但各模型使用的最高推理档位以及实际计算预算可能不同，且模拟经济不能代表所有真实行业，更不是现实投资收益预测。

对企业 AI 项目而言，类似评测可补充知识型考试：通过约束明确的试验环境，测试系统是否能在成本、时间与质量等目标之间作出稳定权衡。上线还需要独立核验结果和异常处置流程。

**点评：** 评价智能体不应只看单轮正确率，更应关注一系列决策累积后的实际结果。

---

### 🧭 No.5 · 金融授权与治理：能力边界要落实为用户控制

**[英国 FCA 调查与提示](https://www.fca.org.uk/news/press-releases/fca-urges-consumers-stay-control-ai-agents-invest-their-behalf) · [美国众议院委员会公告](https://democrats-energycommerce.house.gov/media/press-releases/pallone-announces-february-9-hearing-ai-ceos)**

英国金融行为监管局29日公布一项12月开展的调查（667名英国成年受访者）。在假设可投资100英镑的情景中，12%愿意让智能体无需逐笔批准进行投资，其中8%愿意设限，4%愿意不设限亦不逐笔批准。18至24岁受访者中30%表示已使用过个人智能体，而成年受访者总体为16%。这些是调查结果，并非实际交易规模。

FCA 强调研究辅助与执行权限的差别，建议明确访问范围、行动限制与撤销机制，不把银行密码直接交给智能体。同一日，美国众议院能源与商业委员会宣布将于2027年2月9日邀请 Anthropic、Alphabet、Meta、OpenAI 等公司负责人参加听证。这仍是安排中的听证，并非新的监管法案已通过。

从产品设计看，授权本身需要可理解和可撤销。尤其在财务等涉及财产权益的场景，任务结果不一定可逆，执行前后的核验和用户自主决策比单纯增加自动化级别更重要。

**点评：** 智能体能做什么与应该被允许做什么是两个问题，透明的权限与责任边界将成为实际产品的竞争指标。

---

## 行业观察

12月29日的新动向说明，AI 正在从模型能力展示转向场景部署与治理。摩尔线程推出系统级算力产品，上海将产业应用纳入政策目标，多家机器人企业探索不同市场；与此同时，经营模拟实验和 FCA 调查揭示了连续自主决策的难点。Waymo 获得宾夕法尼亚州部分地区的无安全员驾驶认证是迈向实际服务的一步，但商业载客仍须获得额外批准。AWS 的模型生命周期建议同样值得关注：上游模型变化很快，生产系统必须具备持续评估和迁移能力。未来真正有价值的进展，将体现在可靠运行、实际业务效果，以及明确可控的产品边界。
