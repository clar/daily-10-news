# AI 日报 · 2026-12-17

## 今日焦点

> **前沿模型诉讼 · 通用机器人 · 光互连量产 · 企业 AI 成本**
>
> - **美国多州提起前沿 AI 诉讼**：请求法院要求独立安全监督，限制特定高风险模型的继续训练与发布；起诉不等于禁令已生效。
> - **FTC 公布 Google 儿童隐私和解方案**：拟罚 10 亿美元，要求为受影响儿童提供不含 Gemini 聊天模式的搜索选项。
> - **Physical Intelligence 发布 π₁**：自研评测的物理任务跨度接近 7 分钟，较上一代的 39 秒提高约十倍。
> - **AWS 签订多年光互连供货协议**：意法半导体称金额为数十亿美元，未披露确定的总额或逐年收入。

---

## 热点速览

| # | 新闻标题 | 来源 | 重要度 |
|---|---------|------|--------|
| 1 | 美国多州起诉 OpenAI、Anthropic 等前沿 AI 开发商，请求法院要求独立安全监督 | [新墨西哥州司法部](https://nmdoj.gov/press-release/attorney-general-raul-torrez-leads-bipartisan-lawsuit-against-major-ai-companies-seeking-independent-safety-oversight-and-safer-development-practices/) | ⭐⭐⭐⭐⭐ |
| 2 | FTC 公布 Google 儿童隐私和解方案，拟罚 10 亿美元；法院须批准并签署拟议命令 | [FTC](https://www.ftc.gov/news-events/news/press-releases/2026/12/ftc-will-require-google-pay-record-1-billion-settle-charges-it-violated-childrens-privacy-law) | ⭐⭐⭐⭐⭐ |
| 3 | Physical Intelligence 发布机器人模型 π₁，报告逾 1 万次测试；路透另援引知情人士称融资逾 15 亿美元 | [模型发布](https://www.pi.website/blog/pi1)、[路透](https://www.reuters.com/technology/physical-intelligence-launches-new-model-after-raising-15-billion-new-round-2026-12-16/) | ⭐⭐⭐⭐ |
| 4 | 意法半导体与 AWS 签订第二份多年、数十亿美元级协议，面向 AI 数据中心的光互连供货 | [意法半导体](https://newsroom.st.com/media-center/press-item.html/stmicroelectronics-further-expands-strategic-engagement-with-amazon-web-services-to-supply-lasers-at-scale-for-cloud-optical-interconnect-deployment-in-ai-data-centers-2026-c3431.html) | ⭐⭐⭐⭐ |
| 5 | 路透：Anthropic 商谈约 170 亿美元的 Nvidia 芯片采购融资，尚未确认签约或放款 | [路透](https://www.reuters.com/legal/transactional/goldman-apollo-talks-anthropics-17-billion-chip-financing-bloomberg-news-reports-2026-12-16/) | ⭐⭐⭐⭐ |
| 6 | Ramp 宣布融资 30 亿美元、估值 780 亿美元，计划来年初把模型路由和 AI 支出管理等工具打包 | [Ramp](https://ramp.com/blog/ramp-at-78-billion) | ⭐⭐⭐⭐ |
| 7 | Hugging Face 发布 Tokenizers 1.0，自测局部用例最高较 0.23 快 50 倍；编码输出并非完全一致 | [Hugging Face](https://huggingface.co/blog/tokenizers-v1-release) | ⭐⭐⭐⭐ |
| 8 | 意法半导体宣布引入 Almae 的激光技术能力并发布 ST Lumiere 光互连平台，未披露交易金额 | [意法半导体](https://newsroom.st.com/media-center/press-item.html/stmicroelectronics-acquires-laser-capabilities-from-almae-and-unveils-st-lumiere-2026-c3430.html) | ⭐⭐⭐ |
| 9 | CrowdStrike 宣布将 Falcon 传感器引入启用该集成的 Perplexity Computer 沙箱，向现有安全团队提供运行可见性 | [CrowdStrike](https://www.crowdstrike.com/en-us/press-releases/crowdstrike-brings-the-falcon-platform-to-perplexity-computer/) | ⭐⭐⭐ |
| 10 | WitnessAI 发布 Witness Intent，用上下文判断人和代理的操作是否符合企业政策，效果仍需独立验证 | [WitnessAI 公告](https://www.prnewswire.com/news-releases/witnessai-introduces-first-language-model-trained-to-understand-and-govern-human-and-agentic-behavior-302968568.html) | ⭐⭐⭐ |
| 11 | Google 发布 Gemini Live 1 与 Gemini Live Duplex 1，面向实时音视频对话，Duplex 版本支持双向实时交流 | [Google](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/) | ⭐⭐⭐⭐ |

---

## 深度点评

### 🏆 No.1 · 两起监管事件分别盯住训练监督和默认入口

**[州检察长公告](https://nmdoj.gov/press-release/attorney-general-raul-torrez-leads-bipartisan-lawsuit-against-major-ai-companies-seeking-independent-safety-oversight-and-safer-development-practices/) · [FTC 拟议和解](https://www.ftc.gov/news-events/news/press-releases/2026/12/ftc-will-require-google-pay-record-1-billion-settle-charges-it-violated-childrens-privacy-law)**

州政府在罗得岛联邦法院提起诉讼，被告包括 OpenAI、Anthropic、Google、Meta，以及 DeepSeek、阿里巴巴等企业的相关实体。诉方要求在独立安全监督到位前暂停特定高风险模型的继续训练和发布，不是要求停用所有现有模型。应区分原告请求、法院是否下令，以及最终救济覆盖哪些行为。

Google 案则涉及已经上线的消费产品。FTC 指控，Google 未充分通知家长并取得同意，就为未满 13 岁的儿童默认开启 Gemini 相关功能。拟议命令除 10 亿美元罚款外，还要求提供家长和学校可配置的、不含 Gemini 聊天服务的搜索版本。根据 FTC 公告，拟议命令须由法院批准并签署才有法律效力。

**点评：** 训练侧的独立评估与产品侧的默认开关是两道不同的关。后者更容易具体检查：设置是否真正生效，退出 AI 模式后能否继续使用原服务。

---

### 🚀 No.2 · π₁ 把机器人比较从单个动作推向完整任务

**[Physical Intelligence 技术发布](https://www.pi.website/blog/pi1)**

π₁ 在多模态预训练中将机器人动作与图像、视频、语言一起建模。团队称，它在逾 300 条生成指令、逾 1 万次测试、约 600 小时评测中，能处理比上一代更长的指令链。

公司报告的任务跨度接近 7 分钟，π₀.₇ 为 39 秒。这个数字以专家远程操作同一机器人所需时间衡量任务难度，并由任务进度曲线的 50% 阈值估算，**不是**承诺机器人可以在任何环境下连续自主工作 7 分钟。路透另援引知情人士称，公司融资逾 15 亿美元、估值 206 亿美元；这不是模型测试的证据。

**点评：** 把操作、感知与纠错放进同一个测试，比只看抓取成功率更有用。下一步要看更换场地、机器人或物件以后，完成率、人工介入率与单位任务成本还能否复现。

---

### 🔗 No.3 · AWS 买的不只是带宽参数，还在锁定光器件供给

**[意法半导体供货协议](https://newsroom.st.com/media-center/press-item.html/stmicroelectronics-further-expands-strategic-engagement-with-amazon-web-services-to-supply-lasers-at-scale-for-cloud-optical-interconnect-deployment-in-ai-data-centers-2026-c3431.html) · [光互连平台公告](https://newsroom.st.com/media-center/press-item.html/stmicroelectronics-acquires-laser-capabilities-from-almae-and-unveils-st-lumiere-2026-c3430.html)**

意法半导体将为 AWS 数据中心互连提供磷化铟连续波激光器，称这是双方第二份多年期、数十亿美元级协议。意法半导体向 AWS 发行的认股权证对应最多 1,360 万股，分期归属，且归属条件主要与采购支付挂钩；这不等于 AWS 已持有全部对应股份。

同日公布的 ST Lumiere 则把 Almae 的激光技术及相关制造能力纳入光互连平台。前者提供需求与量产承诺的信号，后者关乎能否满足供货。实际交付节奏、良率和单年确认收入尚不宜从协议规模外推。

**点评：** AI 基础设施的瓶颈不总是算力。芯片互相传数据所需的带宽、功耗和器件供给，都会决定届时新增服务器能否有效使用。

---

### 📐 No.4 · 企业 AI 开始按任务而非按模型做成本管理

**[Ramp 融资与产品公告](https://ramp.com/blog/ramp-at-78-billion) · [Hugging Face 技术发布](https://huggingface.co/blog/tokenizers-v1-release)**

Ramp 一边公布 30 亿美元融资，一边给出把模型路由、工作流工具与 AI 支出管理打包的计划。思路是让较轻的任务走更合适的模型，而不必总用旗舰模型；但预算节省应以等质量任务为前提，不能拿公司的总体客户节省数字当新产品实测。

Hugging Face 从更底层降低分词开销，给出的最高 50 倍来自特定测试，不是端到端推理速度。公司报告绝大多数编码的 token ID 一致，但已有严格依赖 token 边界或计费的服务，仍值得回归验证。

**点评：** 更实用的指标是每个合格结果的总成本：模型调用、前后处理、重试和人工审查都要算进去。

## 行业观察

今天的发布有一条共同线索：使用 AI 的规模越大，买方越需要知道系统何时必须由人接管、每个任务花多少钱、出了错能否追溯。机器人任务跨度、光器件量产和教育场景里的关闭选项看似无关，实际都要求在部署环境中验证产品承诺。
