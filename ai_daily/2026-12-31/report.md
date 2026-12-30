# AI 行业日报 · 2026-12-31

## 今日焦点

> **通用机器人 · 主权算力与模型 · 实时多模态 · 智能体治理**
>
> - **小米发布 Xiaomi-Robotics-2** 公司称同一套权重在未见场景完成超过200项任务，两台机器人在工厂折箱工位连续自主运行20小时。
> - **韩国推进前沿 AI 联合研发计划** 2027年拟投入4.645万亿韩元公共资金，计划由民间控股成立研发公司。
> - **千问更新语音和图像模型** Qwen-Audio-4 与 Qwen-Image-3.5 上架，阿里云正式文档显示新版实时对话支持任务执行期间继续交流。
> - **最高法公布 DABUS 案裁判要旨** AI 系统不是专利法意义上的发明人，但 AI 参与研发并不自动排除技术方案获得专利保护。

---

## 热点速览

| # | 新闻标题 | 来源 | 重要度 |
|---|---------|------|--------|
| 1 | 小米发布通用机器人基础模型 Xiaomi-Robotics-2（12月30日） | [小米机器人官方](https://robotics.xiaomi.com/xiaomi-robotics-2.html) | ⭐⭐⭐⭐ |
| 2 | 韩国公布前沿 AI 公私合作研发计划，明年拟投入4.645万亿韩元公共资金（12月30日） | [科技部会议材料转载](https://ksgc.co.kr/press/156796076) · [Korea Times](https://www.koreatimes.co.kr/business/tech-science/20261230/korea-to-invest-at-least-676-bil-to-set-up-frontier-ai-model-developer) | ⭐⭐⭐⭐ |
| 3 | 阿里云上架 Qwen-Audio-4 实时语音交互、识别及合成系列（12月30日） | [阿里云模型更新](https://docs.modelstudio.console.alibabacloud.com/zh/model-studio/newly-released-models?cb=3) | ⭐⭐⭐⭐ |
| 4 | 最高法知识产权法庭公布 AI 发明人资格案裁判要旨（12月30日） | [最高人民法院](https://ipc.court.gov.cn/zh-cn/news/view-6410.html) | ⭐⭐⭐⭐ |
| 5 | 普渡机器人宣布新增约1.5亿美元融资，投后估值超过20亿美元（12月30日） | [公司公告](https://www.prnewswire.com/news-releases/pudu-robotics-secures-approximately-us150-million-in-new-funding-post-money-valuation-exceeds-us2-billion-302976377.html) | ⭐⭐⭐⭐ |
| 6 | 高德推出具身仿真平台 ABot-Sim 0，验证仿真训练向真实机器人迁移（12月30日） | [公司公告](https://www.prnewswire.com/news-releases/alibabas-amap-unveils-abot-sim-0-embodied-simulation-platform-for-training-robots-to-tackle-real-world-tasks-302976359.html) | ⭐⭐⭐⭐ |
| 7 | 路透社称 Domyn 牵头提交意大利参与欧盟 AI 超级工厂项目的申请（12月30日报道） | [Reuters](https://www.reuters.com/legal/litigation/domyn-leads-italys-bid-host-eu-ai-gigafactory-2026-12-30/) · [欧盟项目公告](https://digital-strategy.ec.europa.eu/en/news/eu-launches-ai-gigafactories-call-boost-europes-computing-capacity-and-unlock-more-eu30-billion) | ⭐⭐⭐⭐ |
| 8 | 腾讯个人 AI 助手“小元”进入邀请体验阶段，媒体发布实测（12月30日） | [应用商店官方介绍](https://apps.apple.com/cn/app/%E5%B0%8F%E5%85%83-%E4%BD%A0%E7%9A%84%E4%B8%AA%E4%BA%BAai/id6826061699) · [科创板日报](https://www.thepaper.cn/newsDetail_forward_34818088) | ⭐⭐⭐ |
| 9 | 腾讯云更新 AI Gateway，统一模型、工具与智能体访问管理（12月30日） | [公司公告](https://www.prnewswire.com/news-releases/tencent-cloud-ai-gateway-unveils-new-version-to-govern-ai-calls-through-a-single-entry-point-302975787.html) | ⭐⭐⭐ |
| 10 | Qwen-Image-3.5 上架，支持多参考图及连续图像编辑（12月30日） | [阿里云模型更新](https://docs.modelstudio.console.alibabacloud.com/zh/model-studio/newly-released-models?cb=3) | ⭐⭐⭐ |
| 11 | 爱奇艺上线真人表演与 AI 场景结合的多季长剧，首季17集（12月30日） | [公司公告](https://www.prnewswire.com/apac/news-releases/iqiyi-advances-ai-assisted-long-form-storytelling-with-the-premiere-of-immortals-over-mortal-love-302976321.html) | ⭐⭐⭐ |

---

## 深度点评

### 🏆 No.1 · 具身模型从单任务测试走向连续运行

**[小米机器人技术发布](https://robotics.xiaomi.com/xiaomi-robotics-2.html) · [高德仿真平台公告](https://www.prnewswire.com/news-releases/alibabas-amap-unveils-abot-sim-0-embodied-simulation-platform-for-training-robots-to-tackle-real-world-tasks-302976359.html) · [普渡融资公告](https://www.prnewswire.com/news-releases/pudu-robotics-secures-approximately-us150-million-in-new-funding-post-money-valuation-exceeds-us2-billion-302976377.html)**

小米12月30日发布第二代通用机器人基础模型。按团队自报，模型不经再次微调、使用同一套权重可在未见环境完成200多项开放任务；在6项复杂操作任务中，使用平均每项不足2小时的相同微调数据，平均成功率超过 Xiaomi-Robotics-1 和 π0.5 的2倍。工厂测试中，两台机器人连续20小时共折叠3,294个纸箱。这是特定工位上的工程试验，不等于任意环境均可20小时无人干预。

同日，高德宣布 ABot-Sim 0，可用仿真生成的三维训练数据帮助机器人适应真实任务。在公司披露的补货试验中，仿真示范从600条增加至1,000条后，成功率由71.67%增至91.67%。这为降低真机示范采集成本提供了另一路径，但不能将单项成功率推广至全部工业流程。

融资也显示应用市场的分化。普渡宣布约1.5亿美元新一轮融资，投后估值超20亿美元，公司称机器人累计出货已超过15万台；此次融资强调产品、产能和全球运营，已出货设备中包括多类商用机器人，不能全部计作通用人形机器人。

**点评：** 通用模型的研究指标正逐步接近客户实际需要的运行时间、产能和适配成本。下一步应追踪多工位复现、长期可用率和维护支出，而不是只看演示数量。

---

### 🚀 No.2 · 韩国拟组建前沿 AI 公司，欧洲争夺大型算力项目

**[韩国科技部会议材料转载](https://ksgc.co.kr/press/156796076) · [韩国时报](https://www.koreatimes.co.kr/business/tech-science/20261230/korea-to-invest-at-least-676-bil-to-set-up-frontier-ai-model-developer) · [Reuters](https://www.reuters.com/legal/litigation/domyn-leads-italys-bid-host-eu-ai-gigafactory-2026-12-30/)**

韩国12月30日科学技术相关部长会议讨论前沿 AI 项目实施方案，计划2027年投入4.645万亿韩元公共资金，参与公司公共持股不超过30%、民间持股至少70%，拟于2027年7月建立运营主体。不同牵头机构参与的联合体面临不同投资要求，资金安排与模型研发都尚在计划阶段。

另一方面，路透社30日援引知情人士称意大利 Domyn 已提交参与欧盟 AI 超级工厂计划的申请。欧盟此前公布的框架拟支持最多7座设施，撬动超过300亿欧元投资，含至少200亿欧元私人投资。意大利本次是参与竞标，不是项目获批、签署采购合同或建成产能。

两者体现国家和地区试图通过公共资金组合民间技术和算力资源，争取前沿模型研发能力。对创业团队而言，能够获取高质量训练环境并获得合理的算力价格，可能比基地的地理归属更直接影响产品竞争力。

**点评：** 资金目标与已交付算力是不同指标。应关注后续联合体合同、硬件交付、电力保障、研发成果以及长期利用率。

---

### 🥉 No.3 · 阿里多模态更新：连续交互与编辑成为产品能力

**[阿里云模型更新记录（12月30日）](https://docs.modelstudio.console.alibabacloud.com/zh/model-studio/newly-released-models?cb=3) · [爱奇艺长剧首播公告](https://www.prnewswire.com/apac/news-releases/iqiyi-advances-ai-assisted-long-form-storytelling-with-the-premiere-of-immortals-over-mortal-love-302976321.html)**

阿里云12月30日上架了 Qwen-Audio-4-Live、TTS、ASR 和 ASR-Streaming。新版实时服务将前台对话与后台复杂任务执行结合，使用户在任务进行中仍能继续对话、补充或取消任务；流式转写新增可选发言人标签。具体延迟及成本仍需用相同任务条件独立测试，不宜仅依产品描述进行排名。

Qwen-Image-3.5 则支持单次输入最多10张参考图、透明背景图像输出，并宣称长达100轮以上编辑能更好保持未编辑部分的一致性。对于复杂图像制作，迭代的可靠性可能较单次出图质量更重要，因为设计流程本身涉及不断修订、版本比较和局部重做。

与此同时，爱奇艺宣布真人表演与生成式 AI 场景结合的长剧正式首播，首季17集、每集约20分钟。它是平台在影视制作中的具体应用，不等于制作成本和观众接受度已获得验证。

**点评：** 多模态产品的价值正逐渐由生成结果本身转向完整工作流。真实生产环境中的误差累积、人工复核及授权管理仍是关键。

---

### 🧭 No.4 · 智能体执行与治理：从消费应用到专利身份

**[最高法裁判要旨](https://ipc.court.gov.cn/zh-cn/news/view-6410.html) · [腾讯“小元”应用介绍](https://apps.apple.com/cn/app/%E5%B0%8F%E5%85%83-%E4%BD%A0%E7%9A%84%E4%B8%AA%E4%BA%BAai/id6826061699) · [腾讯云公告](https://www.prnewswire.com/news-releases/tencent-cloud-ai-gateway-unveils-new-version-to-govern-ai-calls-through-a-single-entry-point-302975787.html)**

最高人民法院知识产权法庭30日公布关于 DABUS 系统的裁判要旨：在现行中国法律下，AI 系统不具备作为专利发明人的资格。该案申请人明确主张自己没有为技术方案的实质性特点作出创造性贡献。法院同时指出，否定 AI 发明人身份，不意味着凡涉及 AI 的技术方案都不可获得专利权；也不当然否定技术贡献。

消费端的智能体则在扩展日常任务执行。腾讯“小元”目前为邀请体验，应用说明列出备忘、日程、订餐出行等功能，下单和电话等动作须用户确认。媒体实测说明它可以连接特定服务，但开放范围、稳定性和实际用户规模尚待观察。

企业端，腾讯云宣布更新 AI Gateway，将模型与工具、智能体纳入统一访问和治理体系。这不仅是接口兼容问题，还涉及应用授权、资源使用记录及成本核算。具体性能及使用成效须通过企业部署验证。

**点评：** AI 工具能够自主参与任务的程度不断提高，但在人类创造性贡献、法律身份及行动权限上的责任边界依然重要。可靠的授权和审计能力应与模型能力并行建设。

---

## 行业观察

年末最后一个交易日之前，前沿 AI 的竞争逐渐呈现多层结构：公共资金与私人资本支持基础设施，商用机器人考验交付和连续运行，图像、语音及智能体产品强调全过程协作，司法和企业治理则持续明确责任边界。今天的模型与工程试验数据大多由发布者自报，尚非经独立多场景复测的普遍结论。观察2027年的关键变量，将是研发投入能否转化为可负担的服务、可重复的部署和可衡量的业务结果。
