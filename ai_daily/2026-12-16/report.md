# AI 日报 · 2026-12-16

## 今日焦点

> **自助微调收口 · 监管机构提议 · 医疗 AI 验证 · 研究资料接入**
>
> - **OpenAI 停止接收新自助微调任务。** 这是既定退役节点，不等于所有已部署模型同日失效。
> - **OpenAI 领导层倡议设立美国联邦 AI 监管机构。** 这是政策主张，不是已经通过的立法。
> - **医学影像 AI 出现三种不同进展。** 英国乳腺筛查试验、牙科软件的 510(k) 许可与细胞图像泛化研究回答的是不同问题。
> - **EBSCO 把学术内容接入测试扩至四个平台。** 接入范围和验证出处，比对话框多一个入口更重要。

采编截至北京时间 12 月 16 日 05:00（12 月 15 日 21:00 UTC）。产品功能与测试范围按发布方披露区分。

## 热点速览

| # | 新闻标题 | 来源 | 重要度 |
|---|---|---|---|
| 1 | OpenAI 按计划停止接受新的自助微调任务，并移除平台的微调选项卡；既有模型仍需查对应退役时间线 | [OpenAI API 退役记录](https://developers.openai.com/api/docs/deprecations) | ⭐⭐⭐⭐ |
| 2 | OpenAI 领导层倡议为 AI 设立美国联邦监管机构，并提出与类似国际机制协调；未见相关机构已经成立 | [美联社报道](https://apnews.com/article/14e2ef3f802a02e266c9feddda746e7a) | ⭐⭐⭐⭐ |
| 3 | Lunit 宣布参与英国 EDITH 试验，是四家参与的 AI 公司之一；试验评估 NHS 乳腺筛查效果与效率 | [Lunit 公告](https://www.prnewswire.com/news-releases/lunit-joins-worlds-largest-ai-assisted-breast-screening-trial-in-the-uk-302967205.html) | ⭐⭐⭐⭐ |
| 4 | DEXIS 宣布 DTX Studio 扩展 AI 功能获 FDA 510(k) 许可，计划在 2027 年初的软件更新上线 | [DEXIS 公告](https://www.prnewswire.com/news-releases/dexis-receives-fda-510k-clearance-for-expanded-ai-capability-in-dtx-studio-302967051.html) | ⭐⭐⭐ |
| 5 | EBSCOhost AI Exchange 扩大测试，覆盖 Claude、Copilot、Gemini 和 ChatGPT；这是测试范围扩展，不是全量发布 | [EBSCO 公告](https://www.prnewswire.com/news-releases/ebsco-information-services-expands-ebscohost-ai-exchange-beta-testing-across-four-major-ai-platforms-302967541.html) | ⭐⭐⭐ |
| 6 | Monarch 推出个人财务助手 Goldi，用账户和家庭财务信息提示潜在节省项；发布方没有给出独立验证的节省幅度 | [Monarch 公告](https://www.prnewswire.com/news-releases/monarch-launches-goldi-an-ai-financial-assistant-that-finds-money-youre-missing-and-helps-you-act-on-it-302968229.html) | ⭐⭐⭐ |
| 7 | UCell 论文研究生物医学视觉模型的规模与跨数据泛化，直接把训练数据获取受限作为问题 | [论文原文](https://www.nature.com/articles/s44488-026-00035-7) | ⭐⭐⭐ |
| 8 | 医学影像差分隐私论文报告：在其评估设置下，预训练数据领域对隐私与效用取舍的影响大于预训练目标 | [论文原文](https://www.nature.com/articles/s44488-026-00047-3) | ⭐⭐⭐ |
| 9 | 创作与部署平台 Creatio 发布 AI Accelerator，主打把工作流设想推进到上线；实际提效仍需独立项目验证 | [Creatio 公告](https://www.prnewswire.com/news-releases/creatio-releases-ai-accelerator-as-part-of-its-platform-to-take-ideas-to-go-live-in-record-time-302967337.html) | ⭐⭐⭐ |
| 10 | Phonecheck 发布 Loupe，用视觉模型按 CTIA 或客户自定标准对二手手机外观分级 | [Phonecheck 公告](https://www.prnewswire.com/news-releases/phonecheck-introduces-loupe-ai-vision-grading-built-to-ctias-wireless-device-grading-scales-302962756.html) | ⭐⭐⭐ |
| 11 | 光伏故障检测论文比较多种机器学习方法，区分电气故障与遮挡事件；研究表现不等于已完成现场部署 | [Scientific Reports](https://www.nature.com/articles/s41598-026-84092-z) | ⭐⭐⭐ |
| 12 | Google DeepMind 发布音乐生成模型 Lyria 4，已在 Flow Music 上线，可用哼唱或短音频作为创作参考 | [DeepMind 公告](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/lyria-4/) | ⭐⭐⭐⭐ |
| 13 | OpenAI 发布比尔猜想预印本，作者声称给出证明；预印本公开不等于已通过独立审查或奖项认定 | [预印本与版本记录](https://github.com/openai/math/blob/main/preprints/Beals-conjecture-and-primes-of-order-three-December-14-2026/README.md) | ⭐⭐⭐⭐ |

## 深度点评

### No.1 · 微调的训练入口和推理寿命要分开看

自助训练是建立新模型的入口，调用已交付模型则是另一项依赖。自助入口停止后，影响最大的是把周期性重训作为常规发布环节的团队。已有工作负载应按具体模型 ID 和退役日期判断，而不是把平台入口关闭理解成所有推理请求立即失败。

如果考虑替代路径，先固定当前任务的评估集和通过标准。提示优化、检索与新训练方案适合不同的失误类型，不能只看通用排行榜决定迁移。

### No.2 · 设立监管机构只是提议，关键是它管哪一段

联邦层面是否设新机构，与什么阶段触发义务，是两项独立设计。如果门槛放在模型开发阶段，需要说明哪些开发者或模型适用、需提交什么证据；如果重点放在特定部署，就要界定哪些应用与损害由部署方承担。美联社报道显示这是厂商所主张的框架，不是已经生效的要求。

### No.3 · 医疗 AI 的许可、试验和泛化证据不是一回事

DEXIS 报告的是一套具体软件功能取得许可，计划上线时间与许可本身不同。EDITH 是评估筛查路径的临床试验，参与试验不能预告它将改善筛查结果。UCell 讨论的是模型能否跨数据条件使用，也不能直接代替临床评价。三者都不是凭一项指标就能外推到不同设备、患者或医疗系统的证据。

### No.4 · 学术资料接入不是把授权和引用问题一起解决

EBSCO 测试扩围的看点，是同一批研究入口能否接进读者已经用的助手。对学校和研究机构，更重要的验收点是回答能否回指原文、读者能否按已有权限打开原文，以及没有访问权限时助手如何说明。四个平台的连接不代表四种体验一致，也不代表数据库开放给所有用户。

## 行业观察

今日的进展多与交付边界有关：谁能提交新训练、哪类功能已经获得许可、学术内容可以通过哪些入口找到。评估企业 AI 时，记录这一层的具体边界，比把一项测试、许可或产品公告直接换算成使用率更有用。
