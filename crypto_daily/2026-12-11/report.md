# 加密日报｜2026-12-11

## 今日焦点

> **以太坊调整 Hegotá 范围 · 纽交所关联平台敲定拟用清算商 · 数字欧元达成政治协议**
>
> - **ACDC #193 将 FOCIL 移出 Hegotá，安排后量子密钥登记。** 登记是迁移准备，不等于验证者已经换签名。
> - **Clear Street 获选为拟议中 NYSE Digital ATS 的清算经纪商。** 拟使用 Avalanche 支持券款对付，平台仍待监管批准。
> - **欧盟理事会与议会就数字欧元达成政治协议。** 立法程序及欧洲央行发行决定仍是后续步骤。

---

## 热门新闻速览

| # | 标题 | 分类 | 要点 |
|---|---|---|---|
| 1 | **Hegotá 推迟 FOCIL，纳入后量子登记** | 技术 | 12 月 10 日 ACDC #193 将 EIP-7805 转为推迟纳入（DFI），将 EIP-8483 后量子材料登记与 EIP-8365 禁止新增旧式 0x00 提款凭证列为计划纳入（SFI）。PQFast 与 PQ-Gasper 两条共识路径仍并行探索；未选定切换路线或主网日期。[官方会议纪要](https://ethereum-magicians.org/t/all-core-devs-consensus-acdc-193-december-10-2026/30538) |
| 2 | **独立共识开发网 pq-devnet-2 测试 leanXMSS** | 技术 | 开发网于 12 月 8 日启动，公开配置为 65,536 个验证者、182 个节点，从创世起测试后量子签名；12 月 10 日会议仍把其结果作为后续讨论的参考；这是测试规模，不是主网验证者换钥数量，也不是跨执行层和共识层的 Hegotá-0。[ethPandaOps 规范](https://notes.ethereum.org/@ethpandaops/pq-devnet-2) · [以太坊进度页](https://pq.ethereum.org/updates/) |
| 3 | **Clear Street 获选为 NYSE Digital ATS 清算经纪商** | 机构 | 12 月 10 日宣布，拟用 Avalanche 支持清算账本，在参与方之间交付代币化股票与稳定币。拟议 ATS 由 Archipelago Trading Services 运营，仍待监管批准。[Clear Street 公告](https://www.clearstreet.io/news/press-releases/clear-street-selected-as-the-clearing-broker-for-nyse-digital-ats) |
| 4 | **Figure 在 $261M 房屋净值信贷证券化中发行链上 AAA 债券** | 采用 | 12 月 10 日披露，FIGRE Trust 2026-HE13 中部分 AAA 级债券原生在链上发行；$261M 是整笔证券化规模，不是当天上链的 AAA 份额金额。[Figure 公告](https://rss.globenewswire.com/news-release/2026/12/10/3419392/0/en/figure-issues-first-aaa-rated-bonds-on-chain-as-part-of-latest-securitization-establishing-path-toward-fully-tokenized-issuance.html) |
| 5 | **数字欧元取得立法政治协议** | 监管 | 12 月 10 日，欧盟理事会与欧洲议会确认达成协议，涉及数字欧元框架和现金可用性保障；不是欧洲央行已发行数字欧元。[欧盟理事会](https://www.consilium.europa.eu/en/press/press-releases/2026/12/10/single-currency-package-council-and-parliament-secure-agreement-on-digital-euro-and-cash-safeguards/) |
| 6 | **美国 HOLD Act 拟为现货 ETP 投资者保护分叉资产权益** | 监管 | 参议员 Lummis 的议案针对单一资产现货数字资产 ETP；其中一项重大分叉判定门槛为分叉资产市值连续 30 个交易日达到参照链资产市值的 10%。还只是议案。[参议员公告](https://www.lummis.senate.gov/press-releases/lummis-introduces-legislation-giving-consumers-rights-if-digital-assets-fork/) |
| 7 | **BitGo 推出托管式安全评估服务** | 安全 | 12 月 10 日公布面向加密及其他行业的 Managed Security，结合自动化分析与安全团队评估；这是服务上线，并非 BitGo 或单一客户通过了全面安全认证。[BitGo 公告](https://www.bitgo.com/press/bitgo-launches-managed-security-pairing-security-expertise-with-advanced-ai/) |
| 8 | **美国 11 月 CPI 环比下降 0.1%** | 宏观 | BLS 于 12 月 10 日公布季调后数据，前月为上涨 0.4%；核心 CPI 环比 +0.2%，整体与核心同比为 +3.7%、+2.9%。这是加息次日发布的新数据，不是美联储利率决议修订。[BLS](https://www.bls.gov/news.release/archives/cpi_12102026.htm) |
| 9 | **美国现货 BTC、ETH ETF 在 12 月 9 日同时净流入** | 行情 | Farside 完整表显示，BTC 净流入 $177.1M，ETH 净流入 $6.1M。12 月 10 日的空白不是零流量。[Farside BTC](https://farside.co.uk/bitcoin-etf-flow-all-data/) · [Farside ETH](https://farside.co.uk/ethereum-etf-flow-all-data/) |
| 10 | **Securitize 与 Finstreet、韩华证券签三方备忘录** | 机构 | 三方在阿布扎比金融周宣布探索中东及亚洲的代币化投资产品分发渠道；不是当地客户已经能买卖指定产品。[The Block](https://www.theblock.co/news/business/2026-12-10-securitize-finstreet-hanwha-tokenization-453201) |

---

## 重点点评

### 🔑 1. 登记下一代密钥，不等于网络已经切换签名

ACDC 把 EIP-8483 推进到 SFI，把此前作为 Hegotá 重点的 FOCIL 延后。变化是优先为后量子迁移搭好登记入口，而不是本次会议敲定所有共识验证流程。

pq-devnet-2 从创世开始测试后量子签名，能验证多客户端在相同配置下协同工作；它不覆盖主网既有验证者全部迁移。跨层 Hegotá-0、主网上的旧密钥过渡、以及正式启用后量子共识，仍要分别核对。[ACDC #193 纪要](https://ethereum-magicians.org/t/all-core-devs-consensus-acdc-193-december-10-2026/30538) · [开发网规范](https://notes.ethereum.org/@ethpandaops/pq-devnet-2)

### 🔑 2. 纽交所项目的新增信息是清算商，不是获批上线

Clear Street 将为拟议平台提供清算，并计划让证券腿与稳定币付款腿在同一笔结算中交换。这个安排回答了谁做清算、打算怎么交割，没有回答平台何时获批、哪些证券和稳定币入选。

它也不是此前 Cboe 与 Ondo 合作的同一项目。后续应分别观察监管文件、准入名单与实际成交，而不是把行业合作公告合并成一次上线。[Clear Street 公告](https://www.clearstreet.io/news/press-releases/clear-street-selected-as-the-clearing-broker-for-nyse-digital-ats)

### 🔑 3. Figure 案例要区分整单规模与链上份额

这次证券化总额为 $261M，原生上链仅对应其中部分 AAA 债券。Navra 报告两位机构投资者使用买入、托管、融资流程，显示用途不只停留在记录股权或债权归属。

后续更值得观察的是具体上链金额、二级市场成交量、融资期限和抵押条件。没有这些数据，不能从整单规模推算链上流动性。[Figure 公告](https://rss.globenewswire.com/news-release/2026/12/10/3419392/0/en/figure-issues-first-aaa-rated-bonds-on-chain-as-part-of-latest-securitization-establishing-path-toward-fully-tokenized-issuance.html) · [Navra 采用报道](https://www.theblock.co/news/defi/2026-12-10-navra-figure-aaa-onchain-heloc-bonds-custody-financing-454237)

### 🔑 4. 数字欧元的变量是发行与受理，不是稳定币市值

政治协议给后续立法和实施提供基础，但数字欧元是否发行、何时发行仍要看欧洲央行决定。它即使落地，也是公共货币的一种支付方式，不等于欧元稳定币新增流通量。

如果要判断对支付渠道的实际影响，应看银行和支付机构接入、商户受理和离线支付如何上线，而不是只统计框架是否通过。[欧盟理事会](https://www.consilium.europa.eu/en/press/press-releases/2026/12/10/single-currency-package-council-and-parliament-secure-agreement-on-digital-euro-and-cash-safeguards/)

### 🔑 5. HOLD Act 针对的是基金处置权，不是决定哪条链合法

按议案，发行商要预先披露分叉政策，并原则上自分叉日起保留分叉资产 180 日；对达到门槛的重大分叉，保护还可能延续。即便提案成为法律，也不是要求基金立即向个人分发新币。

其意义在于限制基金在分叉后的单方面处置，投资者仍要看产品文件如何界定可取得的权益。当前没有因这项议案而改变现有基金的规则。[参议员公告](https://www.lummis.senate.gov/press-releases/lummis-introduces-legislation-giving-consumers-rights-if-digital-assets-fork/)

## 市场脉搏

**北京时间 12 月 11 日 05:00（12 月 10 日 21:00 UTC）**。Coinbase Exchange 美元现货，取该时点 15 分钟 K 线开盘价，与 24 小时前同口径比较。

| 标的 | 美元 | 较 24 小时前 |
|---|---:|---:|
| [BTC](https://api.exchange.coinbase.com/products/BTC-USD/candles?start=2026-12-09T21:00:00Z&end=2026-12-10T21:15:00Z&granularity=900) | $47,304.20 | −5.65% |
| [ETH](https://api.exchange.coinbase.com/products/ETH-USD/candles?start=2026-12-09T21:00:00Z&end=2026-12-10T21:15:00Z&granularity=900) | $1,462.98 | −2.69% |
| [SOL](https://api.exchange.coinbase.com/products/SOL-USD/candles?start=2026-12-09T21:00:00Z&end=2026-12-10T21:15:00Z&granularity=900) | $58.82 | −5.16% |

**美国现货 ETF：**最后完整交易日为美东 12 月 9 日，BTC +$177.1M、ETH +$6.1M；12 月 10 日尚未形成完整可核实统计。[Farside BTC](https://farside.co.uk/bitcoin-etf-flow-all-data/) · [Farside ETH](https://farside.co.uk/ethereum-etf-flow-all-data/)
