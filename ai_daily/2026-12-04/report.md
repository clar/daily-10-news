# 2026-12-04 AI 日报

## 今日焦点

> **物理仿真 · 开放视觉 · 平台问责 · 企业落地**
>
> - **Mistral 预览汽车碰撞模型 Crashtral。** 用于提前筛选设计，权重计划在 2027 年 1 月开放。
> - **Ai2 发布 Molmo 3。** 4B 和 8B 两个版本开放权重、训练数据和代码，能理解图像和视频中的空间关系。
> - **欧委会初步认定 Meta 未充分应对诈骗广告。** 这是《数字服务法》调查的初步结论，不是罚款决定。
> - **Cloudflare 将全面迁移到后量子密码的目标提前至 2027 年。** 防御路线图提速，不等于现有 HTTPS 已被攻破。

截至北京时间 2026-12-04 05:00（12 月 3 日 21:00 UTC）。

---

## 热点速览

| # | 新闻标题 | 来源 | 重要度 |
|---|---------|------|--------|
| 1 | 欧委会初步认定 Meta 未充分评估和缓解 Facebook、Instagram 上的诈骗广告风险 | [欧盟委员会](https://digital-strategy.ec.europa.eu/en/news/commission-preliminarily-finds-meta-breach-digital-services-act-failure-protect-instagram-and) | ⭐⭐⭐⭐ |
| 2 | Mistral 推出汽车正面碰撞仿真模型 Crashtral 早期预览，权重计划明年 1 月发布 | [Mistral](https://mistral.ai/news/mistral-crash-dynamics/) | ⭐⭐⭐⭐ |
| 3 | Ai2 开放 Molmo 3，两个版本同时提供训练数据与代码 | [Ai2](https://allenai.org/blog/molmo3) | ⭐⭐⭐⭐ |
| 4 | MiniMax 发布 M4，官方 API 更新日志列出新旗舰 | [MiniMax](https://platform.minimax.io/docs/release-notes/models) | ⭐⭐⭐⭐ |
| 5 | Cloudflare 将全面后量子迁移目标由 2029 年提前至 2027 年 | [Cloudflare](https://blog.cloudflare.com/project-quantum-leap/) | ⭐⭐⭐⭐ |
| 6 | Tech Mahindra 计划向 5 万名员工部署 Gemini Enterprise，覆盖工程、职能与运营部门 | [Tech Mahindra](https://www.techmahindra.com/insights/press-releases/techm-and-google-cloud-expand-strategic-partnership/) | ⭐⭐⭐ |
| 7 | Zeta Global 签约收购客户数据平台 Tealium，约定交割对价 5.25 亿美元，另有业绩挂钩对价 | [SEC 披露](https://www.sec.gov/Archives/edgar/data/1851003/000119312526485185/zeta-20261202.htm) | ⭐⭐⭐ |
| 8 | 腾讯启动 CarbonX 3.0，征集极端天气、工业减排和基础设施设计领域的 AI 项目 | [腾讯公告](https://www.prnewswire.com/news-releases/tencent-launches-carbonx-3-0-to-bring-ai-into-the-physical-world-for-climate-action-302955552.html) | ⭐⭐⭐ |
| 9 | LangSmith Engine 新增 Goals，按业务目标分析智能体运行记录并提出改进建议 | [LangChain](https://www.langchain.com/blog/goal-oriented-agent-improvement-langsmith-engine) | ⭐⭐⭐ |
| 10 | OpenEvidence 推出面向美国医疗机构的企业版，不收软件许可费与集成费 | [OpenEvidence](https://portal.openevidence.com/) | ⭐⭐⭐ |

---

## 深度点评

### 🏆 No.1 · 欧委会把 AI 诈骗广告放回平台风险管理

**[欧盟委员会公告](https://digital-strategy.ec.europa.eu/en/news/commission-preliminarily-finds-meta-breach-digital-services-act-failure-protect-instagram-and)**

欧委会初步认为，Meta 未充分评估并缓解 Facebook 和 Instagram 的诈骗广告风险。委员会称，调查涉及数百万条欺诈广告，在欧盟累计产生数十亿次展示。展示不是独立受众人数，风险敞口也不是已确认的损失。

监管关注的是平台如何识别、评估和降低风险，并不局限于给 AI 生成内容加标签。Meta 可就初步意见答辩；截至截稿，欧委会没有在这份公告中作出最终违规或罚款决定。

**点评：** 标签帮助读者识别合成内容，但不能替代广告审核。更有用的指标是欺诈广告从投放到下架用了多久，以及被下架的广告能否换个账号再次投放。

---

### 🏎️ No.2 · Crashtral 把碰撞模拟移到设计前期

**[Mistral 发布与研究说明](https://mistral.ai/news/mistral-crash-dynamics/)**

Crashtral 预测汽车在正面碰撞中如何变形。Mistral 称，其最大版本有 15 亿参数，使用了覆盖八种车辆的约 4 万次整车碰撞仿真做预训练。目前处于早期预览，计划于 2027 年 1 月公开权重。

如果客户数据能复现推理速度和准确度，工程师可以先筛掉明显不合适的变体，把高保真仿真和物理测试集中在少数候选上。关键限制是效果取决于训练和验证覆盖；对新车型、不同材料或其他碰撞方向，不能直接套用论文结果。

**点评：** 有价值的是让工程师更早排除坏设计，而不是让模型替代实车验证。

---

### 🧪 No.3 · Ai2 开放 Molmo 3，重点是空间理解而非浏览网页

**[Ai2 发布与评测说明](https://allenai.org/blog/molmo3)**

Molmo 3 是视觉语言模型，不是上一期的 MolmoWeb 2 网页智能体。Ai2 发布 4B 和 8B 版本，并公开训练数据和代码，将场景几何理解、物体定位与分割放进同一个模型。

在 Ai2 公布的 SACo/Gold 分割测试中，Molmo 3 8B 的平均交并比为 84.0，专业模型 SAM 3 为 92.2。这个差距说明，通用模型能同时处理多种视觉任务，但不能据此认定它已取代专用模型。

**点评：** 开放训练材料让团队有机会在自己的拍摄角度和场景上跑复测。能不能找准目标，以及没有目标时会不会乱指，比能否解释图片更重要。

---

### 🔐 No.4 · Cloudflare 提前后量子迁移，不等于加密已失守

**[Cloudflare 迁移路线图](https://blog.cloudflare.com/project-quantum-leap/)**

Cloudflare 宣布把全面后量子迁移的目标从 2029 年提前至 2027 年，理由之一是 AI 加快了相关研究。它公布的是平台升级计划，不是对某项算法已经被现实攻破的认定，也不意味着今天的 HTTPS 连接已失去保护。

迁移不仅涉及加密连接，还涉及认证、证书、客户端兼容和旧系统退场。大型服务商可以先加速自己的部分，生态能否同步迁移仍要看浏览器、证书和企业系统的支持进度。

**点评：** 值得关注的是可核对的部署进度，而不是把研究进展直接翻译成“加密已失效”。

---

## 行业观察

今天几项发布的关键词不是同一个“上线”：Mistral 给的是**早期预览**，Tech Mahindra 披露的是**部署计划**，Zeta 公告的是**签约**。跟踪落地时，分别看第三方复测、实际使用量与交割公告，比把这三件事都算成已兑现的成果更有用。
