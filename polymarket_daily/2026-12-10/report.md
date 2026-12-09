# Polymarket 日报 · 2026-12-10

## 今日焦点

- **美联储已加息 25 基点。** [联储声明](https://www.federalreserve.gov/newsevents/pressreleases/monetary20261209a.htm)确认联邦基金目标区间升至 4.00%–4.25%。上一期对应档报 97.80%；本期为 99.95%，Gamma 仍标记为已提出结算，未最终结算。
- **市场转向 1 月会议。** 同一事件中，加息 25 基点档报 66.00%，不变档报 31.50%；不是联储对下次会议的承诺。
- **法国选举：两档次序反转。** 利斯纳尔从 37.05% 升至 39.35%，勒庞由 37.95% 至 37.85%；两者的市场报价差从勒庞领先 0.90 个百分点变为利斯纳尔领先 1.50 个百分点。

名义截点为 2026-12-09 21:00 UTC（上海 12 月 10 日 05:00）；Gamma 实际采集完成于 21:02:35–21:02:36 UTC（上海 05:02:35–05:02:36）。这是实时快照，不是整点回溯。成交量和流动性是事件级数据；百分比为指定子市场展示报价，不是客观概率或可成交价。

## 热门市场速览

按 Gamma 的活跃且未关闭事件的 24 小时成交量排序，排除体育、电竞及暴力相关事件。12 月联储决议未出现在此榜样本中，其所述子市场状态另行核对。

| # | 事件 | 分类 | 指定结果展示价 | 24h 成交量 | 流动性 |
|---|---|---|---|---|---|
| 1 | [2028 年美国民主党总统提名](https://polymarket.com/event/democratic-presidential-nominee-2028) | 政治 | 奥卡西奥-科尔特斯：1.40% | $1.42M | $65.93M |
| 2 | [《时代》2026 年度人物](https://polymarket.com/event/time-person-of-the-year-2026) | 文化 | 马姆达尼：89.00% | $1.11M | $792K |
| 3 | [美联储 2027 年 1 月决议](https://polymarket.com/event/fed-decision-in-january-20260729233815502) | 经济 | 加息 25 基点：66.00%；不变：31.50% | $979K | $544K |
| 4 | [比特币 12 月触及价位](https://polymarket.com/event/what-price-will-bitcoin-hit-in-december-2026) | 加密 | 上探 $52,500：74.50% | $877K | $2.04M |
| 5 | [比特币 12 月 9 日触及价位](https://polymarket.com/event/what-price-will-bitcoin-hit-on-december-9-2026) | 加密 | 上探 $52,000：13.05% | $877K | $405K |
| 6 | [以色列下次选举后总理](https://polymarket.com/event/who-will-be-the-next-prime-minister-of-israel-after-the-next-election) | 政治 | 埃森科特：96.10% | $839K | $5.69M |
| 7 | [比特币年内触及价位](https://polymarket.com/event/what-price-will-bitcoin-hit-before-2027) | 加密 | 下探 $40,000：25.05% | $790K | $4.00M |
| 8 | [2028 年美国总统选举](https://polymarket.com/event/presidential-election-winner-2028) | 政治 | 奥卡西奥-科尔特斯：0.60% | $783K | $52.87M |
| 9 | [下一届法国总统选举](https://polymarket.com/event/next-french-presidential-election) | 政治 | 利斯纳尔：39.35%；勒庞：37.85% | $715K | $32.02M |
| 10 | [比特币 12 月 7–13 日触及价位](https://polymarket.com/event/what-price-will-bitcoin-hit-december-7-13-2026) | 加密 | 下探 $40,000：4.50% | $622K | $805K |

## 重点点评

- **已发生的决定与未结束的结算可以同时存在。** [12 月加息 25 基点子市场](https://gamma-api.polymarket.com/markets/3215008)为 `proposed`，且 `closed=false`。政策决定以联储声明为准，结算进度以市场状态为准。1 月的 66.00% 和 31.50% 是同一快照的不同结果，不作未验证的跨日报价比较。
- **比特币：同门槛不等于同时间窗。** 年内下探 $40,000 档（1339768）从 35.90% 降至 25.05%，本周独立的 $40,000 档报 4.50%。年档条款看指定期间内 Binance BTC/USDT 一分钟 K 线低点，不是现货收盘。
- **《时代》年度人物：同一结果的报价明显上升。** 马姆达尼在 Gamma 报 89.00%；这个值是合约报价，不是杂志已公布结果的证据。
- **法国与以色列：报价不是民调。** 法国两档反转，以色列埃森科特同一子市场从 94.50% 升至 96.10%。各自判定的是指定职位归属。

## 报价与流动性说明

[平台定价说明](https://help.polymarket.com/en/articles/13364488-how-are-prices-calculated)：通常显示买卖中间价，价差超过 10¢ 时改用最近成交价。以本期 1 月加息 25 基点档为例，66.00% 是展示值，Gamma 买卖两侧报价字段为 65¢ 和 67¢；两侧数字都不反映足以承接给定数量的深度。事件级流动性不等于子市场订单簿深度。

## 新上线市场

Gamma 起始时间榜前十项均在名义截点之后，包含短周期加密和天然气系列；样本未返回事件 24 小时成交量与流动性数值，不能写成零。

## 分类概览

- **经济**：12 月决议转入结算流程，1 月决议位列本期筛选后成交榜第三。
- **政治**：流动性榜前三为 2028 年美国民主党提名、美国总统大选和共和党提名，分别为 $65.93M、$52.87M、$33.13M。
- **加密**：同一资产的日、周、月、年合约都有成交，比较前需明确方向、价格门槛和时间窗。

来源：[Gamma 24 小时成交榜](https://gamma-api.polymarket.com/events?limit=20&active=true&closed=false&order=volume24hr&ascending=false&offset=0) · [流动性榜](https://gamma-api.polymarket.com/events?limit=20&active=true&closed=false&order=liquidity&ascending=false&offset=0) · [起始时间榜](https://gamma-api.polymarket.com/events?limit=20&active=true&closed=false&order=startDate&ascending=false&offset=0)

> 仅供信息参考，不构成投资或交易建议。
