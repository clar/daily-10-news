# 加密日报 · 2026-12-18

## 今日焦点

> **现货反弹 · Zcash 主网上线抗量子签名 · 链上借贷监管划边界**
>
> - **BTC $46,062.42**：与前一日同一时点相比上涨 5.24%，ETH 上涨 10.09%。
> - **Zcash NU8 已激活**：新透明地址可采用抗量子签名，不会自动保护旧地址，也未上线抗量子隐私池。
> - **SEC 公司融资部工作人员发表意见**：分析的是特定非证券加密资产借贷池，不是对所有 DeFi 产品的豁免。
> - **欧盟通过第 22 轮对俄制裁**：扩大针对加密基础设施及相关服务商的措施。

---

## 热门新闻速览

| # | 标题 | 分类 | 要点 |
|---|------|------|------|
| 1 | **[BTC、ETH、SOL 同步反弹](https://docs.cdp.coinbase.com/exchange/reference/exchangerestapi_getproductcandles)** | 行情 | Coinbase 现货美元对北京时间 05:00 快照较前日分别上涨 5.24%、10.09%、7.74%。 |
| 2 | **[美国现货 BTC ETF 已披露部分继续净流出](https://farside.co.uk/btc/)** | 机构 | 12 月 16 日已披露合计约 −$281.6M；截至本期尚未核实 17 日完整数据。 |
| 3 | **[Zcash NU8 激活](https://forum.zcashcommunity.com/t/nu8-is-live-post-quantum-signatures-arrive-on-zcash-mainnet/60258)** | 技术 | 区块 3,685,000 启用 Bonsai 哈希签名支持的可选透明地址，钱包支持分批到来。 |
| 4 | **[SEC 工作人员解释部分链上借贷池的证券法适用](https://www.sec.gov/newsroom/speeches-statements/corpfin-statement-onchain-lending-pools-121626)** | 监管 | 16 日声明聚焦非证券加密资产和管理方能否实质影响出借人的收益。 |
| 5 | **[欧盟通过第 22 轮制裁](https://finance.ec.europa.eu/news/eu-adopts-22nd-package-sanctions-against-russia-2026-12-17_en)** | 监管 | 17 日通过，涉及俄罗斯及第三国的加密平台、钱包及支付基础设施；具体范围须看法律文本。 |
| 6 | **[Robinhood 信托银行申请仍待审](https://apps.occ.gov/CAS/home/details?FilingID=1zpZ3888PoQG&FilingSubtypeID=1093&FilingTypeID=2)** | 机构 | OCC 记录拟设 Robinhood National Trust Bank，监管收件时间为 12 月 9 日；不是已发牌。 |
| 7 | **[Curve 为跨链区块预言机增加 Chainlink](https://news.curve.finance/adding-chainlink-to-the-curve-block-oracle/)** | 技术 | 16 日宣布添加第二个独立的 Ethereum 区块哈希来源；分网络配置不能一概视为已上线。 |
| 8 | **[Ducat 宣布比特币主网借贷开放](https://www.ducatprotocol.com/)** | DeFi | 16 日宣布可用原生 BTC 抵押借出 UNIT；BTC 留在基础层，不等于没有额外的协议和清算风险。 |
| 9 | **[Spark 年化净收益转负](https://data.spark.finance/financials#run-rate)** | DeFi | 17 日 06:50 UTC 官方快照约 −$521,398/年，属于运行率估计，不是已发生的全年亏损。 |
| 10 | **[市场情绪指数仍处极度恐惧](https://alternative.me/crypto/fear-and-greed-index/)** | 数据 | 17 日 UTC 读数 8/100，较 16 日 6/100 回升；涨价未使情绪指标脱离该档。 |

---

## 重点点评

### 🔑 1. 价格反弹不等于 ETF 资金已经回流

BTC、ETH、SOL 在本期同一交易场所截点同步上涨；其中 ETH 涨幅最大。另一方面，[Farside](https://farside.co.uk/btc/) 在 12 月 16 日已披露数据中，FBTC 和 IBIT 分别净流出约 $137.9M 和 $120.8M。现货价格和 ETF 申赎既不是同一观察窗口，也不是同一指标。17 日完整申赎数据尚未核实，不能据此确定反弹由机构新增买盘驱动。

### 🔑 2. Zcash 的抗量子签名已上主网，但隐私和迁移是两件事

[Zcash Foundation](https://forum.zcashcommunity.com/t/nu8-is-live-post-quantum-signatures-arrive-on-zcash-mainnet/60258)确认，新一类透明地址使用哈希签名方案 Bonsai。旧地址里的资金不会自动获得新保护，且新地址的金额、转账公开。升级也停止向旧 Sapling 隐私池转入新资金，已有资金仍可转出；专用抗量子隐私池是后续工作，不能与本次升级混为一谈。

### 🔑 3. SEC 工作人员区分“合约有权限”和“权限能改变收益”

[工作人员声明](https://www.sec.gov/newsroom/speeches-statements/corpfin-statement-onchain-lending-pools-121626)分析两种情形：没人能改规则的合约，以及虽设权限、但这些权限不能实质影响出借人回报的合约。对声明描述的非证券资产借贷池，工作人员认为收益来自预先设定的规则，而不是第三方的关键管理活动。它不是委员会规则，也没有给带主动管理、动态配置收益的金库统一结论。

### 🔑 4. Spark：运营收入、既有回购和拟议销毁分别看

[官方财务页](https://data.spark.finance/financials#run-rate)显示，约 $10.38M 年化净收入扣除约 $10.90M 年度运营预算，运行率转成约 −$0.52M。回购仍可能使用此前拨款，并不等于经营收益恢复；[治理提议](https://forum.skyeco.com/t/28579/1)拟销毁已回购的 SPK，也不是一笔新买盘。本期未确认该销毁已执行。

## 市场脉搏

[Coinbase 现货蜡烛接口](https://docs.cdp.coinbase.com/exchange/reference/exchangerestapi_getproductcandles)：北京时间 12 月 18 日 05:00（UTC 12 月 17 日 21:00），取该分钟开价并与前一日同分钟开价相比。**BTC $46,062.42（+5.24%）、ETH $1,488.82（+10.09%）、SOL $58.03（+7.74%）**。加密现货连续交易，这不是日线收盘，也不是全市场汇率。

[Alternative.me 恐惧与贪婪指数](https://alternative.me/crypto/fear-and-greed-index/) 12 月 17 日 UTC 为 **8/100（极度恐惧）**。可跟踪反弹之后全日申赎是否转正，以及同口径快照的涨幅能否延续；两项尚不构成趋势确认。
