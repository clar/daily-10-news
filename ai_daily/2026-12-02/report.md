# AI 日报 · 2026-12-02

## 今日焦点

> **开放权重 · 推理芯片 · 深度研究 · 算力长租**
>
> - **Amazon 发布 Ergo**：开放权重，Bedrock 输入／输出每百万词元分别为 1／3 美元。
> - **AWS 推出 Trainium3SR**：面向推理场景；Trainium4 仍预计 2027 年下半年可用。
> - **Ai2 发布 DR Tulu 2**：40 亿参数研究智能体，实测增益高度依赖搜索工具。
> - **英伟达预告 Nemotron 4 Super**：首款 Nemotron 4 系列模型预计 2027 年初可用，本次不是全面上线。

> 截至北京时间 12 月 2 日 05:00（12 月 1 日 21:00 UTC）。发布、预览与计划可用时间分别标注。

---

## 热点速览

| # | 新闻标题 | 来源 | 重要度 |
|---|---------|------|--------|
| 1 | Amazon 发布开放权重推理模型 Ergo，Bedrock 首发价为每百万输入／输出词元 1／3 美元 | [Amazon](https://www.aboutamazon.com/amazon-ergo)、[Bedrock 模型卡](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0.html) | ⭐⭐⭐⭐ |
| 2 | AWS 公布面向推理的 Trainium3SR 与 Trn3SR 系统；Trainium4 可用时间仍为 2027 年下半年 | [Amazon 芯片公告](https://www.aboutamazon.com/news/aws/aws-trainium3sr-ai-inference-chip) | ⭐⭐⭐⭐ |
| 3 | Ai2 发布 40 亿参数深度研究智能体 DR Tulu 2 及模拟训练环境框架 DR-Anything | [Ai2](https://allenai.org/blog/dr-tulu2) | ⭐⭐⭐⭐ |
| 4 | 英伟达公布 Nemotron 4 Super 路线，预计 2027 年初可用；3.5 Decision 计划 12 月中旬发布 | [NVIDIA](https://nvidianews.nvidia.com/news/nvidia-open-models-advance-frontier-for-enterprises-and-industries) | ⭐⭐⭐⭐ |
| 5 | Hut 8 宣布与一家未具名的前沿模型开发商签署 18 年、总值 72 亿美元的 AI 数据中心租约 | [Hut 8 公告](https://www.hut8.com/news-insights/press-releases/hut-8-signs-18-year-usd7-2-billion-lease-with-a-developer-of-frontier-ai-models-and-launches-its) | ⭐⭐⭐⭐ |
| 6 | 英伟达与 SpaceX 公布面向轨道计算的 Kyber Galaxy 平台；平台发布不等于在轨数据中心已投入运行 | [NVIDIA](https://nvidianews.nvidia.com/news/nvidia-launches-vera-rubin-nvl72-space-computing-platform-in-partnership-with-spacex) | ⭐⭐⭐ |
| 7 | AWS Greenlight 进入预览，可在智能体本身之外执行企业批准的操作规则 | [AWS 技术博客](https://aws.amazon.com/blogs/aws/aws-builds-for-more-ambitious-agents/) | ⭐⭐⭐ |
| 8 | 诺基亚、英伟达与 T-Mobile 在洛杉矶体育场馆验证商用无线网络上的视频分析与机器人应用 | [Nokia](https://www.nokia.com/newsroom/nokia-and-nvidia-validate-ai-ran-for-real-world-physical-ai-applications-with-t-mobile/) | ⭐⭐⭐ |
| 9 | AWS 公布团队共享版 Kiro Crew：团队可把工程任务交给共享智能体，并把反馈整理成可审阅技能 | [AWS 开发者主题演讲公告](https://aws.amazon.com/blogs/aws/aws-builds-new-paths-from-idea-to-app-for-developers/) | ⭐⭐⭐ |
| 10 | Ai2 公布 Olmicro 系列，开放从 2.75 亿到 27 亿参数的五个小型语言模型及中间训练检查点 | [Ai2](https://allenai.org/blog/beyond-the-model)、[Ai2 模型卡](https://huggingface.co/allenai/olmicro-2.7b-base) | ⭐⭐⭐ |
| 11 | Synopsys 披露与英伟达一周年合作进展，面向芯片及系统工程任务后训练 Nemotron 模型 | [Synopsys](https://news.synopsys.com/2026-12-01-Synopsys-Showcases-Engineering-and-Design-Achievements-on-Anniversary-of-Strategic-Partnership-with-NVIDIA) | ⭐⭐⭐ |

---

## 深度点评

### 🏆 No.1 · Amazon 同时用开放权重和自研芯片压低推理成本

**[Amazon Ergo 公告](https://www.aboutamazon.com/amazon-ergo) · [Bedrock 模型卡](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0.html) · [Trainium3SR 公告](https://www.aboutamazon.com/news/aws/aws-trainium3sr-ai-inference-chip)**

Amazon 发布面向软件工程和智能体工作流的 Ergo。模型权重允许下载、修改和商用，但须遵守 Amazon 的专用许可及可接受使用政策。Bedrock 标价为每百万输入词元 1 美元、输出词元 3 美元；Amazon 报告其标准部署能达到每秒 400 个以上输出词元。

AWS 同时公布 Trainium3SR，将 Trainium3 与新的 SRAM 芯片组合用于推理。Amazon 公布的特定配置上限为每秒 2,200 个输出词元，不是标准 Bedrock 端点的普遍速度保证。Trainium4 此次是进展披露，目标仍为 2027 年下半年可用。

企业横向比较时，最好约定任务成功率、上下文和并发量，再测每次成功所需的费用及延迟。否则，最高吞吐和平均账单会变成两条互不相干的曲线。

**点评：** Amazon 给企业的不只是一个新模型，而是自托管与云端托管两种选择。真正能让客户换模型的，是在相同成功率下把整项任务做得更便宜。

---

### 🚀 No.2 · Ai2 的 40 亿参数智能体，强在会搜而不只是会答

**[Ai2 发布说明](https://allenai.org/blog/dr-tulu2) · [Ai2 技术报告](https://allenai.org/papers/dr-tulu2)**

Ai2 发布 DR Tulu 2 和模拟训练环境框架 DR-Anything。Ai2 在 10 项评测中报告，40 亿参数版本在开放深度研究智能体比较里领跑 9 项；这是项目团队的评测，不等于通用大模型能力领先。

同一团队在九项任务上比较有无搜索：DR-Tulu2-4B 不搜索时均分 7.9，起始模型为 6.9；允许搜索后分别为 48.8 和 31.4。差距主要出现在允许检索的条件下，不能把结果解释为模型学会了独立记住全部答案。

**点评：** 小模型不必把所有知识装进权重；如果能找对材料、核对事实并留下出处，就能做好一部分研究任务。

---

### 🧠 No.3 · Nemotron 4 Super 定位企业长任务，本次先公布路线

**[英伟达开放模型公告](https://nvidianews.nvidia.com/news/nvidia-open-models-advance-frontier-for-enterprises-and-industries) · [英伟达本地 AI 博客](https://blogs.nvidia.com/blog/local-ai-openshell-rtx-spark-gtc-dc/)**

英伟达在华盛顿 GTC 公布 Nemotron 4 Super，定位企业智能体和长时间运行任务。官方预计它将在 2027 年初可用；同一公告中的 Nemotron 3.5 Decision 是另一款专用决策模型，计划 12 月中旬发布。

英伟达的竞争点不只是提供模型，也包括让客户在自己的基础设施中部署、微调和管理模型。厂商披露的速度与准确性数字仍需要在真实硬件和工作流中验证，这次公告本身不保证客户今天可以下载或使用 Nemotron 4 Super。

**点评：** 采购者应等权重、许可和评测条件齐备，再比较运行成本。明年可用的模型，不该算进今天能部署的清单。

---

### 🏗️ No.4 · Hut 8 用 18 年租约支撑新的 AI 数据中心建设

**[Hut 8 公司公告](https://www.hut8.com/news-insights/press-releases/hut-8-signs-18-year-usd7-2-billion-lease-with-a-developer-of-frontier-ai-models-and-launches-its)**

Hut 8 宣布与一家未具名的前沿 AI 模型开发商签订 18 年、总值 72 亿美元的租约，并将自行负责建设。公司称约 200 兆瓦已通电、已并网的公用事业电力容量支持项目，目标在 2027 年第二季度完成建设。72 亿美元是全期合同额，不是当期收入，电力容量也不是已经上线的 IT 算力。

长租可以给建设方一条更清晰的需求曲线，但验收时间、租户履约和设备成本仍会影响回报；公告没有公开租户身份，不宜按市场猜测填名。

**点评：** 长期合同证明有人预订，不等于项目已交付。接下来更值得跟踪的是通电之后多久才能开始计租。

---

## 行业观察

今天的发布分成两条线：一边降低智能体每次推理的价格，另一边为可持续运行的系统签电力、基础设施和管控规则。比较这批方案时，先问什么时候可用，再问部署条件，以及多少成本能换来一次可靠交付。
