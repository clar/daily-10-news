# 加密日报｜2026-12-07

## 今日焦点

周日加密现货反弹：截至北京时间 12 月 7 日 05:00，Coinbase 的 BTC 回到 **46,751.31 美元（+8.31%）**，ETH 回到 **1,450.98 美元（+10.10%）**。同日以太坊基金会发出一项范围明确的安全警告：**部分应用使用的 BN254 不应继续被视为安全，但普通钱包里的 ETH 和代币不受这则警告影响。** 另一边，Aave 周末复盘显示，急跌窗口内约 3.99 亿美元债务被偿还，新增缺口不到 1 美元；局部抵押品的成交深度仍是短板。 [Coinbase BTC 数据](https://api.exchange.coinbase.com/products/BTC-USD/candles?start=2026-12-06T21:00:00Z&end=2026-12-06T21:15:00Z&granularity=900) · [以太坊基金会](https://blog.ethereum.org/en/2026/12/06/bn254-security-warning) · [Aave 治理论坛](https://governance.aave.com/t/market-report-aave-during-the-4-5-december-crash/26674)

## 热门新闻速览

| # | 热点 | 发生了什么 |
|---|---|---|
| 1 | **周末现货回升** | BTC、ETH、SOL 较前一日同刻分别上涨 8.31%、10.10%、10.13%；BTC 仍低于 12 月 4 日同刻的 48,707.17 美元。[Coinbase BTC 数据](https://api.exchange.coinbase.com/products/BTC-USD/candles?start=2026-12-04T21:00:00Z&end=2026-12-06T21:15:00Z&granularity=900) |
| 2 | **以太坊基金会对 BN254 发出安全警告** | 12 月 6 日，研究人员建议把 BN254 视为不安全，包括面对非量子攻击者；建议 Tornado Cash 用户在未来数周从可信入口有序取回资金。普通钱包无需因这则警告操作；公告没有报告成功攻击。[基金会公告](https://blog.ethereum.org/en/2026/12/06/bn254-security-warning) |
| 3 | **Linea 回应 BN254 警告** | Linea 表示未发现攻击，当前不要求用户操作，并计划公布证明系统路线图和额外保护措施；这不是新证明系统已上线的公告。[Linea 官方帖](https://x.com/LineaBuild/status/2129588252923277581) · [官方帖存档](https://coinalerts.org/news/articles/724117/) |
| 4 | **Vitalik 呼吁加快共识签名迁移** | 他将验证者签名的长期安全顾虑与此次 BN254 应用警告区分开，主张加速转向基于哈希的密码方案；所引部分信息未经公开证实，未宣布新的主网部署日期。[Vitalik 原帖](https://x.com/VitalikButerin/status/2129619578712195422) · [The Defiant](https://thedefiant.io/news/security/buterin-says-faster-post-quantum-consensus-plan-is-in-the-works) |
| 5 | **Aave 披露 12 小时清算复盘** | LlamaRisk 12 月 5 日报告显示，V3、V4 合计偿还 3.991 亿美元债务，实现的新增缺口不到 1 美元；部分 rETH 抵押头寸仍受退出深度限制。[LlamaRisk 报告](https://governance.aave.com/t/market-report-aave-during-the-4-5-december-crash/26674) |
| 6 | **ACDT #106 讨论后量子开发网取舍** | 北京时间 12 月 7 日 22:00 议程包括 Hoodi 客户端发布、后量子共识开发网准备度，以及是否把非后量子 EIP 从执行层开发网移出；后者是 12 月 5 日提出的测试范围建议，不是主网决议。[开发者议程](https://github.com/ethereum/pm/issues/2328) |
| 7 | **Binance 公布 BTC 冷钱包迁移安排** | 交易所 12 月 6 日称未来几天会分批转入新冷钱包，并公布核验地址；平台称这是内部转账，用户不需采取行动。这是操作安排，不等于全部迁移已完成。[Binance 公告](https://www.binance.com/en/square/post/12-06-2026-binance-to-move-btc-to-new-cold-wallet-addresses-in-batches-over-coming-days-395897461148553) |
| 8 | **更多矿池打包 Espresso 抗量子实验交易** | 12 月 6 日公开索引报道显示，四家矿池的区块纳入了一组共七笔实验交易。这是在现有规则下进行的主网实验，不是 Bitcoin 共识升级或旧有资金自动受保护。[项目浏览器](https://quantum.espressosys.com/) · [报道](https://crypto.news/bitcoin-mining-pools-espresso-quantum-resistant-transactions/) |
| 9 | **Deribit 年末 BTC 期权持仓集中于 12 月 25 日** | 截至 12 月 6 日 19:20 UTC，Andra Markets 按 Deribit 数据统计，该到期日名义未平仓约 91 亿美元，较现价上下各偏离 20% 的行权价相比，低行权价一侧的隐含波动率更高。[衍生品快照](https://andramarkets.com/crypto/derivatives/) |
| 10 | **Zcash 开发团队区分持币者意向与安全决策** | ZODL 12 月 6 日表示赞同非正式民调三项措施的方向，但不把投票当作决定安全响应或密码方案的授权；后量子签名仍在审查，未定激活区块。[ZODL 声明](https://x.com/zodl_co/status/2129480443875426785) · [公开民调](https://zakura.com/voting/) · [The Defiant](https://thedefiant.io/news/blockchains/zodl-says-zcash-security-shouldn-t-be-put-to-a-vote) |

## 重点点评

### 1. 先区分应用证明、验证者签名和普通钱包

BN254 关系到部分应用如何验证零知识证明，不等于普通钱包签名或以太坊验证者签名已失效。基金会对相关应用的建议是核查额外防护；终端用户则应区分自己使用的是哪项服务，避免把专门针对 Tornado Cash 的指引套到所有钱包。12 月 5 日 Anthropic 与 OpenAI 的联合声明也未点名具体受影响算法，不能据此断言两家公司已经证实 BN254 或 BLS12-381 遭到实用攻击。[基金会公告](https://blog.ethereum.org/en/2026/12/06/bn254-security-warning) · [联合声明](https://www.anthropic.com/news/joint-statement-cryptography)

### 2. Aave 的低坏账与 rETH 的低流动性并不矛盾

报告窗口为 12 月 4 日 18:00 至 5 日 06:00 UTC；V3 偿还 3.885 亿美元，V4 偿还 1,060 万美元。“不到 1 美元”是该窗口的新增缺口，不是没有用户被清算。rETH 二级市场相对协议兑换率一度折价约 7%，说明预言机采用的估值不等于大额头寸马上能成交的价格。评估抵押品时，除了看抵押率，还要看压力时的退出容量。[LlamaRisk 复盘](https://governance.aave.com/t/market-report-aave-during-the-4-5-december-crash/26674)

### 3. 安全研发提速，先体现为测试范围变化

ACDT #106 的新讨论是执行层开发网是否优先保留后量子相关 EIP，以减少同时测试的变量。测试网拟精简、某项 EIP 从候选范围移出、主网部署新签名，是三个不同的决定。会议截至截稿尚未开始，也没有因此改变 Hoodi 或主网激活安排。[ACDT #106](https://github.com/ethereum/pm/issues/2328)

### 4. 被打包的是实验交易，不是全网迁移

Espresso 的进展表明多家矿池可以在 Bitcoin 现行规则下纳入这类实验。它没有改变网络对现有地址的默认保护，也没有回答原生迁移如何覆盖旧钱包、托管账户及长期未动用的资金。接下来要分开看主网实验、正式提案和最终激活。[PQSB 浏览器](https://quantum.espressosys.com/)

### 5. 周日现货反弹，期权下行保护仍较贵

同一日可以同时出现现货大涨和下行保护溢价。约 91 亿美元是某一到期日的名义未平仓余额，不是待售 BTC，也不是预期现金流。一侧隐含波动率更高，描述的是该时点的期权定价，不代表市场已经确定方向。[Deribit 数据汇总](https://andramarkets.com/crypto/derivatives/)

## 市场脉搏

**北京时间 12 月 7 日 05:00（12 月 6 日 21:00 UTC）**。Coinbase Exchange 美元现货，取该时点 15 分钟 K 线开盘价，与 24 小时前同口径比较；不是 UTC 日收盘或多平台均价。

| 标的 | 美元 | 较 24 小时前 |
|---|---:|---:|
| [BTC](https://api.exchange.coinbase.com/products/BTC-USD/candles?start=2026-12-05T20:55:00Z&end=2026-12-06T21:15:00Z&granularity=900) | 46,751.31 | +8.31% |
| [ETH](https://api.exchange.coinbase.com/products/ETH-USD/candles?start=2026-12-05T20:55:00Z&end=2026-12-06T21:15:00Z&granularity=900) | 1,450.98 | +10.10% |
| [SOL](https://api.exchange.coinbase.com/products/SOL-USD/candles?start=2026-12-05T20:55:00Z&end=2026-12-06T21:15:00Z&granularity=900) | 62.21 | +10.13% |

**美国现货 ETF：**截稿前无新常规交易日数据。最近一笔仍是美东 12 月 4 日（周五），BTC 现货 ETF 净流出 **5.357 亿美元**，ETH 现货 ETF 净流出 **7,000 万美元**。这是上一个交易日数据，不是周末资金流。[Farside BTC](https://farside.co.uk/bitcoin-etf-flow-all-data/) · [Farside ETH](https://farside.co.uk/ethereum-etf-flow-all-data/)
