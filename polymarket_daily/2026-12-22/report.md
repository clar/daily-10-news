# Polymarket 日报 · 2026-12-22

## 今日焦点

> **比特币价位 · AI 信用与算力成本 · 1 月联储决议**
>
> - **比特币年内下探 $40,000**：YES 展示价 30.85%，上一期同一合约为 21.95%。
> - **AI 债务信用事件**：Nscale 25.00%、CoreWeave 18.50%、OpenAI 7.50%，后三者不构成互斥选项。
> - **联储 1 月会议**：加 25 基点 84.50%，不变 14.50%；较上一期分别变动 −1.00 和 +1.00 个百分点。

## 热门市场速览

北京时间 12 月 22 日 05:07:01 开始抓取 [Gamma API](https://gamma-api.polymarket.com/events?active=true&closed=false&limit=50&order=volume24hr&ascending=false)。从成交量榜筛选 11 条，保留原名次而非重排。成交量与流动性取事件级，YES 展示价取列出的子合约。

| # | 市场 | 分类 | YES 展示价 | 24h 成交量 | 流动性 |
|---|---|---|---|---|---|
| 8 | [比特币年内触及价位](https://polymarket.com/event/what-price-will-bitcoin-hit-before-2027) | 加密 | 下探 $40,000 30.85% | $673K | $5.06M |
| 9 | [比特币 12 月触及价位](https://polymarket.com/event/what-price-will-bitcoin-hit-in-december-2026) | 加密 | 下探 $42,500 59.25% | $672K | $2.23M |
| 10 | [2028 年美国共和党总统提名](https://polymarket.com/event/republican-presidential-nominee-2028) | 政治 | 万斯 31.05%；鲁比奥 22.65% | $612K | $33.50M |
| 13 | [法国总统选举](https://polymarket.com/event/next-french-presidential-election) | 政治 | 玛丽娜·勒庞 46.85%；戴维·利纳尔 29.45% | $540K | $39.82M |
| 14 | [2028 年前 AI 公司信用事件](https://polymarket.com/event/which-ai-companies-default-before-2028) | 科技 | Nscale 25.00%；CoreWeave 18.50%；OpenAI 7.50% | $470K | $1.01M |
| 18 | [2028 年美国总统选举](https://polymarket.com/event/presidential-election-winner-2028) | 政治 | 奥索夫 16.55%；鲁比奥 9.55% | $404K | $51.19M |
| 23 | [英伟达 CEO 人事变动](https://polymarket.com/event/jensen-huang-out-as-nvidia-ceo-again-byptptpt) | 科技 | 2027 年底前 34.50% | $365K | $289K |
| 24 | [年底 Arena 文本榜榜首归属](https://polymarket.com/event/which-company-has-best-ai-model-end-of-2026) | 科技 | OpenAI 60.00%；Anthropic 34.50% | $353K | $1.92M |
| 25 | [美联储 2027 年 1 月决议](https://polymarket.com/event/fed-decision-in-january-20260729233815502) | 宏观 | 加 25 基点 84.50%；不变 14.50% | $351K | $3.08M |
| 31 | [2026 年票房冠军](https://polymarket.com/event/highest-grossing-movie-in-2026) | 文娱 | 《蜘蛛侠：崭新之日》99.35% | $279K | $8.65M |
| 34 | [2027 年 1 月 H100 平均租价](https://polymarket.com/event/h100-average-rental-price-in-january-2027) | 科技 | 指数均值高于 $2.50 76.50% | $264K | $240K |

## 重点点评

- **比特币下探报价同步上行，门槛和起算日不同。** 年内 $40,000 同合约较上一期上升 8.90 个百分点，12 月 $42,500 同合约上升 17.40 个百分点。两者都看规则窗口内币安 BTC/USDT 一分钟线最终最低价，而非年底收盘。月度 $42,500 合约从创建时起计，不能把两个价格相减来倒推特定区间的概率。
- **信用事件不是破产的同义词。** Nscale 较上一期下降 1.50 个百分点，CoreWeave 与 OpenAI 持平。规则还可涵盖达到定义门槛的未付款、契约违约或困境重组；不同公司可以分别满足条件。这些报价既不相加，也不是评级或债券利差。
- **H100 市场衡量特定指数，不是任意云厂商的报价。** 结算使用 Ornn OCPI-H100 在 2027 年 1 月的已最终确定日值算术平均，四舍五入到美分。单日越过 $2.50 不等于月均越过；该指数也不能直接换算为某一家供应商的实际账单。
- **Arena 榜首是窄口径。** 规则指定美东 12 月 31 日中午查看 Arena 文本榜、关闭风格控制。它不覆盖代码、视频、价格或企业部署表现，不能泛化成所有用途的最强模型。
- **联储市场只覆盖一次会议。** 合约比较 2027 年 1 月会议前后联邦基金目标区间上限；加 25 基点从 85.50% 到 84.50%，不变从 13.50% 到 14.50%。不是全年路径，也不是官方指引。

## 套利与异常信号

同一事件下也可能混有不同质量的报价。共和党提名分项中，API 有一个子合约显示 49.00%，但该项没有买一、卖一为 98.00%，因此不纳入上述比较。展示价不等于成交价；事件级流动性也不是某个子合约的盘口深度。

## 新上线市场

[按开始时间排序的样本](https://gamma-api.polymarket.com/events?active=true&closed=false&limit=50&order=startDate&ascending=false)前列多为批量生成的加密资产短周期涨跌合约。开始时间并非首次挂牌时间，本期不将这批条目写成新增主题。

## 分类概览

所列 11 条中：加密 2 条、政治 3 条、科技 4 条、宏观 1 条、文娱 1 条。同一标的跨不同期限的报价不是独立信号。

> 本报告仅供信息参考，不构成任何投资或交易建议。Polymarket 在部分司法管辖区可能受到限制。
