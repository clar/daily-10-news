# 2026-12-11 AI 日报

## 今日焦点

> **生成式 AI 版权上诉 · Gemini 语音与眼镜 · 从模型到实际工作流**
>
> - **Getty 在英国上诉败诉。** 法院驳回的是针对 Stable Diffusion 模型权重的二次版权侵权上诉，并未裁定未经许可训练普遍合法。
> - **Google 发布两款 Gemini 转写模型。** 实时版面向电话和语音代理，批量版支持最长 8 小时录音，付费层较前代便宜 37%。
> - **Gemini 智能眼镜正式开售。** Google、Samsung 与两个眼镜品牌把实时翻译、导航和相机问答带到美国和韩国零售市场。
> - **读频谱图不等于会听。** 新预印本发现，同一组视觉语言模型有备选答案时能认出不少单词，去掉选项后正确率大幅下降。

采编窗口：截至上海时间 12 月 11 日 05:00（12 月 10 日 21:00 UTC）的过去 24 小时。

---

## 热点速览

| # | 新闻标题 | 来源 | 重要度 |
|---|---------|------|--------|
| 1 | 英国上诉法院驳回 Getty 对 Stability AI 的二次版权侵权上诉，焦点是模型权重是否构成侵权复制品 | [英国国家档案馆：判决全文](https://caselaw.nationalarchives.gov.uk/ewca/civ/2026/1599) | ⭐⭐⭐⭐ |
| 2 | Gemini Transcribe 1 和 Live 1 上线：批量版支持最长 8 小时录音，实时版针对电话和嘈杂环境优化 | [Gemini API 发布说明](https://aistudio.google.com/docs/changelog#12-10-2026) | ⭐⭐⭐⭐ |
| 3 | 内置 Gemini 的 Gentle Monster、Warby Parker 智能眼镜开售，首发美国和韩国 | [Google](https://blog.google/innovation-and-ai/technology/xr-ar/google-intelligent-eyewear-on-shelf/) | ⭐⭐⭐⭐ |
| 4 | OpenAI 承诺向旧金山住房计划提供最高 1 亿美元贷款；这是融资承诺，不是已拨付捐款 | [OpenAI](https://openai.com/index/investing-in-san-francisco-housing/) | ⭐⭐⭐ |
| 5 | 《时代》将 Anthropic CEO Dario Amodei 选为 2026 年度人物 | [TIME](https://time.com/article/2026/12/10/person-of-the-year-2026-dario-amodei/) | ⭐⭐⭐ |
| 6 | TCS 与 Agfa-Gevaert 签署多年全球 IT 转型协议，将为后者建设 AI 驱动的技术基础并简化运维 | [TCS](https://www.tcs.com/who-we-are/newsroom/press-release/tcs-selected-by-agfa-to-support-ai-led-transformation-global-it-operations) | ⭐⭐⭐ |
| 7 | SpectroBench 预印本提出 500 道频谱图读写题，测试六款视觉语言模型 | [arXiv：作者预印本](https://arxiv.org/abs/2612.15377) | ⭐⭐⭐ |
| 8 | ElevenLabs 披露 Pocket FM 已把合成配音、配乐和音效接入有声剧工作流；约 30 万是平台创作者数，不是 AI 工具活跃人数 | [ElevenLabs](https://elevenlabs.io/blog/pocket-fm) | ⭐⭐⭐ |
| 9 | Google 发布下半年反诈观察，提示警惕生成式 AI 参与的情感诈骗和实时视频冒充 | [Google 反诈公告](https://blog.google/innovation-and-ai/technology/safety-security/fraud-scams-advisory-december-2026/) | ⭐⭐⭐ |
| 10 | ChatGPT 网页和 Codex Web 一度出现错误率升高；OpenAI 状态页已标记恢复 | [OpenAI Status](https://status.openai.com/incidents/c2mx5gsw) | ⭐⭐⭐ |

---

## 深度点评

### 🏆 No.1 · Getty 败诉，英国法院划清了模型权重与训练行为的边界

**[英国上诉法院判决：Getty Images v Stability AI](https://caselaw.nationalarchives.gov.uk/ewca/civ/2026/1599)**

英国上诉法院 12 月 10 日驳回 Getty 的上诉。就本案适用的二次侵权条款而言，法院认为要构成侵权复制品，相关物品必须是作品全部或实质部分的复制品，或包含这样的复制品。判决同时分析了无形的模型权重能否算作条款所指的「物品」。

「训练时复制过图片」与「发布的模型权重本身含有作品的复制品」是两个问题。上诉法院并没有给未经授权的训练、生成结果或其他司法辖区的争议作出一揽子裁决。判决还明确区分了英国争议和 Getty 在美国的诉讼。

后续看点是其他案件能否提出具体的训练数据、权重或输出证据，以及不同法律对这些证据分别如何适用。

**点评：** 这不是「AI 可以免费训练」的通行证。赢家是 Stability 在这个具体上诉中的抗辩，不是整个行业的版权免责。

---

### 🎙️ No.2 · Gemini 转写拆成两路：长音频算单价，实时通话算体验

**[Google：Gemini API 发布说明](https://aistudio.google.com/docs/changelog#12-10-2026)**

批量版 Gemini Transcribe 1 支持最长 8 小时音频、逐词时间戳和 93 种语言；最多 8 人的说话人区分仅适用于不超过 15 分钟的音频。Google 披露，批量版付费层比 Gemini 3.5 Transcribe 低 37%，折算约每分钟 0.0032 美元。

实时版面向电话和语音代理，支持 8 kHz、16 kHz 电话音频；两款模型均支持最多 1,000 个自定义术语。对于客服，一次说对人名、订单号或产品简称，可能比平均识别准确率的小幅提升更有用。

开发团队可用同一批真实录音，分别看噪声下专有词和数字的错误率、对话轮次延迟、人工纠错时间。批量转写单价下降，不等于整个语音代理的成本同幅下降。

**点评：** 先把最容易误听的名字和号码放进验收集，再看模型排行榜。前者比后者更接近实际账单。

---

### 👓 No.3 · Gemini 眼镜走进零售店，下一关是每天愿不愿戴

**[Google：智能眼镜开售公告](https://blog.google/innovation-and-ai/technology/xr-ar/google-intelligent-eyewear-on-shelf/) · [Samsung：首发与设备说明](https://news.samsung.com/global/samsung-announces-december-release-for-intelligent-eyewear-bringing-a-smarter-way-to-see-the-world)**

这次不是预购：Gentle Monster 和 Warby Parker 的新品已在首发市场美国、韩国进入销售。Google 展示的用途包括超过 70 种语言的实时翻译、耳边导航，以及利用相机让 Gemini 回答眼前的问题；要使用 Gemini，需要兼容设备和年满 18 岁的帐号，部分功能另有限制。

眼镜真正降低的是操作成本。看到菜单或路牌时，不必先停下来找手机，就能听到翻译或下一步导航。但捷径能否变成习惯，还取决于户外续航、网络稳定性、公开场合说话是否尴尬，以及旁人是否知道相机在工作。

接下来更值得看使用频率和退货反馈，而不是门店演示能覆盖多少场景。

**点评：** 如果眼镜每天能少让人掏几次手机，它就有价值；如果只是把手机聊天机器人挪到耳边，新鲜感未必撑得过一个月。

---

### 🔬 No.4 · SpectroBench 揭示「有选项」和「真听懂」的差距

**[arXiv：SpectroBench](https://arxiv.org/abs/2612.15377)**

这份预印本用 500 道题测试六款视觉语言模型。输入不是音频，而是把声音画成图的频谱图。表现最好的四款模型在十选一的真人单词任务中答对 64% 至 76%，没有选项时则只答对 6% 至 11%。

研究还评估了模型用代码画频谱图，再把图转回音频的能力。在短语生成实验中，评测所用语音识别器辨认出约一半到五分之四的词。两项任务的输入和评分不同，不能把这个结果视为它们已经能代替原生语音识别或合成系统。

值得追踪的是开放题分数能否提升，以及不同口音、背景噪声和录音设备是否会放大差距。数据集与结论来自作者预印本，尚不代表独立验证结果。

**点评：** 多选题告诉你模型能排除多少干扰项；没有提示词可选时，它能自己读出多少，才接近使用场景。

---

## 行业观察

今天最值得放在一起看的是转写模型和 AI 眼镜：前者得在真实电话里听对关键内容，后者得在用户不方便拿手机时帮上忙。两者都不能只看演示或平均分。另一边，Getty 判决提醒开发者，争议会落在训练、权重和输出这些不同环节，保存清楚的数据来源与使用记录，比把单个判决读成全面许可更务实。
