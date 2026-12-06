# 美股日报｜2026-12-07

## 今日焦点

**今天北京时间 07:00 和 10:00 是两次不同的开盘。** IBKR 文档显示，周日美东 18:00 起，仅部分替代交易系统提供 Early 时段；三小时后纳斯达克和 NYSE Arca 的交易所夜盘才计划启动。上述时段均在本期 05:00 截稿之后。美东周日没有常规收盘，最新正式收盘仍是周五 12 月 4 日。

## 热门新闻速览

| # | 类别 | 新闻 | 为什么重要 | 来源 |
|---|---|---|---|---|
| 1 | 券商路由 | **IBKR 的周日 Early 时段对应北京时间周一 07:00–10:00**，仅由 IBEOS、Blue Ocean 等替代交易系统提供流动性。 | 07:00 能看到部分股票报价，不等于纳斯达克或 NYSE Arca 已开盘。 | [IBKR 客户端说明](https://www.ibkrguides.com/releasenotes/cp-2026.htm)、[IBKR TWS 说明](https://www.ibkrguides.com/releasenotes/prod-2026.htm) |
| 2 | 券商订单 | **IBKR 改用 Early、Early + Day；直接提交到 OVERNIGHT 的订单将被拒绝。** 只需要交易所扩展时段的，可区分 Day + Outside RTH 与包含 Early 的订单。 | 以前的直连路由和新订单标签并不等价；自动化下单也要检查旧设置。 | [IBKR 更新说明](https://www.ibkrguides.com/releasenotes/prod-2026.htm) |
| 3 | 交易所 | **纳斯达克及 NYSE Arca 夜盘均计划北京时间周一 10:00 起步**；纳斯达克新增时段至美东 03:55，NYSE Arca 夜盘至 04:00。 | 同样是 23 小时机制，交易所子时段的边界不完全相同。美股常规时段依然是美东 09:30–16:00。 | [纳斯达克](https://www.nasdaqtrader.com/TraderNews.aspx?id=ETA2026-77)、[NYSE Arca](https://www.nyse.com/publicdocs/nyse/markets/nyse-arca/rule-interpretations/2026/Extended_Hours_Trading_%28Arca_Equities%29_%2811.10.2026%29.pdf) |
| 4 | 矿业 | **Barrick 12 月 5 日公告，巴基斯坦 Reko Diq 铜金项目已暂停全部现场作业**。 | 这是明确的运营变化；公司公告没有给出复工时间，也不足以判断长期产量影响。 | [Barrick 公告](https://www.barrick.com/English/news/news-details/2026/barrick-confirms-fatalities-following-attack-at-reko-diq/default.aspx) |
| 5 | IPO | **Authentic Brands 据报正为赴纽约上市接洽投行**，消息称估值可能为 250 亿至 300 亿美元。 | 这是 Sky News 消息、由路透转述；该区间不是发行定价，也没有公开上市时间表。 | [路透报道](https://www.investing.com/news/stock-market-news/authentic-brands-lines-up-banks-for-new-york-ipo-sky-news-reports-5069608) |
| 6 | 医药日历 | **礼来（LLY）创新日**定于北京时间 12 月 7 日 22:00 开始。 | 公司面向投资者介绍研发；演示不等于监管批准。 | [礼来投资者关系](https://investor.lilly.com/events/event-details/lilly-innovation-day-2026) |
| 7 | 核燃料日历 | **Centrus Energy（LEU）投资者日**设在俄亥俄州离心分离工厂，直播定于北京时间 12 月 7 日 22:00。 | 可关注产能扩张、投资需求与订单兑现节奏。 | [Centrus 公告](https://www.centrusenergy.com/news/centrus-energy-to-host-investor-day-on-december-7-2026/) |
| 8 | 贸易数据 | **美国 10 月商品与服务贸易数据**将于北京时间 12 月 8 日 21:30 公布。 | 除总差额外，可看进口和出口各自变化，避免把差额缩小一概当成需求强。 | [BEA 发布日历](https://www.bea.gov/news/schedule) |
| 9 | 货币政策日历 | **北京时间 12 月 10 日 03:00 美联储公布决议及经济预测**；下一场为当晚 21:30 的美国 11 月 CPI。 | 利率决议与 CPI 发布相隔 18.5 小时，是两个不同的市场事件。 | [美联储](https://www.federalreserve.gov/newsevents/2026-December.htm)、[BLS](https://www.bls.gov/schedule/2026/12_sched_list.htm) |
| 10 | 市场基准 | **周末没有新一轮现金市场收盘**。上周五最终纳指跌 2.37%，罗素 2000 跌 0.21%；两者全周仍小幅上涨。 | 开盘前不应把周五的指数收盘、周一夜盘或期货报价并为同一条数据。 | [AP 周五正式收盘](https://apnews.com/article/3bc4ddd96bd53fd0f3b81dafae86ad06) |

## 重点点评

### 🔑 1. 07:00 看 ATS，10:00 才是交易所夜盘

券商把替代交易系统与交易所时段接到一个入口，并不意味着背后拥有同样的流动性。设有隔夜委托的用户，值得检查四项：时效选项、有没有直接指定旧 OVERNIGHT 路由、标的是否合资格，以及当时实际报价的买卖差价。普通会话收盘价不因夜盘扩容而改变。

### 🔑 2. 周一先盯个股与广度，不把夜盘当作全市场投票

周五标普跌约 1.47%，但上涨成分股比下跌成分股多；科技权重拖累指数与全市场普跌不是一回事。如果周一早盘只看到个别科技股跳空，可以等常规开盘后用大小盘差异和上涨家数交叉验证。

### 🔑 3. Reko Diq 已停工，影响时长仍不是已知数

Barrick 确认的事实是现场运营暂停。没有复工时间和新的项目指引，就不能把停工直接换算成铜供应损失或公司下一季收入变动。后续更有信息量的是复工安排、项目进度更新和公司对资本开支的说明。

### 🔑 4. 传闻中的估值不是可成交的发行价

Authentic Brands 的潜在上市是周日新增报道，数字来自媒体消息，不是招股书。真正可比的资料要等公开披露，如发行股数、借款、现有股东出售比例，以及净筹资用途。

## 市场脉搏｜美东 12 月 4 日正式收盘

美东 12 月 6 日周日没有常规交易收盘。北京时间本期截稿时，券商 Early 与交易所夜盘均尚未按计划开始。

- 标普 500：**7,297.07（−1.47%）**
- 纳斯达克综合：**24,186.78（−2.37%）**
- 道琼斯工业平均：**50,760.79（−0.77%）**
- 罗素 2000：**2,772.90（−0.21%）**
- VIX：**21.67**（12 月 4 日，Cboe）

来源：[AP](https://apnews.com/article/3bc4ddd96bd53fd0f3b81dafae86ad06)、[Cboe](https://www.cboe.com/tradable-products/vix)。
