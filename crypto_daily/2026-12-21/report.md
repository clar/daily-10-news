# 加密日报 · 2026-12-21

## 今日焦点

> **周末现货 · 跨链桥恢复 · 稳定币抵押 · 代币化基金**
>
> - **现货持续交易、ETF 无周末申赎数据**：最新完整交易日仍是美东 12 月 18 日。
> - **Metis 官方桥仍暂停**：项目披露约 12,025 METIS 的估算准备金缺口，主网出块和桥服务状态要分开看。
> - **监管文件继续细化边界**：USDC 在不同衍生品体系的抵押用途各有条件；代币化 ETF 的不行动函也不等于全面豁免。

---

## 热门新闻速览

| # | 标题 | 分类 | 要点 |
|---|------|------|------|
| 1 | **[常规证券市场休市时加密现货仍交易](https://docs.cdp.coinbase.com/exchange/reference/exchangerestapi_getproductcandles)** | 行情 | 同一交易所、同一截点的 BTC、ETH、SOL 报价见文末。 |
| 2 | **[BTC 现货 ETF 周度仍为净流出](https://farside.co.uk/btc/)** | 机构 | 美东 12 月 14–18 日合计约净流出 $902.4M，周五的 $12.6M 净流入没有改变周度方向。 |
| 3 | **[Metis 官方桥暂停后发布调查更新](https://www.metis.io/bridge)** | 安全 | 12 月 20 日项目披露升级已处理约 13,921 METIS；桥仍暂停，无恢复日期。 |
| 4 | **[ICE US 提交 USDC 抵押规则文件](https://www.cftc.gov/IndustryOversight/IndustryFilings/TradingOrganizationRules/69419)** | 监管 | 12 月 18 日文件对应指定合约的保证金用途，不等于所有账户均可使用。 |
| 5 | **[Kalshi Klear 拟将 USDC 纳入合格抵押品](https://www.cftc.gov/filings/orgrules/rules12162670811.pdf)** | 监管 | 12 月 16 日文件，限初始保证金，不等同于现金变动保证金。 |
| 6 | **[WisdomTree 代币化 ETF 获 SEC 工作人员有条件不行动函](https://www.sec.gov/rules-regulations/no-action-interpretive-exemptive-letters/division-investment-management-staff-no-action-interpretive-letters/wt-tok-etf-response-121526)** | 监管 | 12 月 15 日背景：拟以传统和链上两种记账形式表示同一类别基金份额。 |
| 7 | **[SEC 刊登券商数字资产规则提案](https://www.govinfo.gov/content/pkg/FR-2026-12-17/html/2026-25711.htm)** | 监管 | 12 月 17 日《联邦公报》文本涉及净资本和客户保护等券商规则，意见期至 2027 年 2 月 16 日。 |
| 8 | **[Aave 动态额度限速进入实施提案审阅](https://governance.aave.com/t/arfc-dynamic-caps-oracle-rate-limiter/26219)** | 生态 | 12 月 18 日更新，参数约束额度调整，审阅不代表已生效。 |
| 9 | **[Sky 12 月 17 日综合执行提案仍待落地确认](https://financial.skyeco.com/governance/spells/2026/executive-vote-2026-12-17-dssexeclib-msc-tmf.md)** | 生态 | 涵盖 11 月结算、资金管理及代理执行事项，不能把提案当成链上执行。 |
| 10 | **[Kraken 推出 BTC 抵押借 USDC 的链上产品](https://blog.kraken.com/product/borrow/introducing-onchain-borrow)** | 采用 | 12 月 14 日背景：交易平台提供入口，底层借贷市场和客户可用性另行区分。 |
| 11 | **[家乐福披露内部跨境稳定币付款](https://www.carrefour.com/sites/default/files/2026-12/Press%20Release%20-%20Carrefour%20completes%20its%20first%20international%20financial%20transfer%20using%20%20blockchain-based%20stablecoins.pdf)** | 采用 | 12 月 17 日背景：法国总部至亚洲子公司完成首笔；不代表门店已接受稳定币。 |

---

## 重点点评

### 🔑 1. Metis 恢复的是一部分服务 — 出块不等于跨链兑付恢复

按 Metis 团队 12 月 20 日公开更新，Andromeda 主网持续出块，[官方桥](https://www.metis.io/bridge)仍暂停。项目估计在假设链上余额全部可赎回时，桥的准备金缺口约为 12,025 METIS；这是工作估算，不是最后的用户损失金额。

下一项关键证据是准备金对账和恢复公告，而不是主网是否持续出块。持有未完成跨链交易记录的用户应以官方公告为准，不重复提交，不信任所谓迁移或补偿链接。

### 🔑 2. 稳定币进入保证金名单 — 先分清哪一层接收

[ICE US 文件](https://www.cftc.gov/IndustryOversight/IndustryFilings/TradingOrganizationRules/69419)讨论的是承载客户头寸的机构在特定合约中接受 USDC；[Kalshi Klear 文件](https://www.cftc.gov/filings/orgrules/rules12162670811.pdf)则把用途限定为初始保证金。

两份文件都不说明个人交易账户可立即充值，也不能推导出清算损益直接用同一种稳定币结付。真正影响客户的是参与机构、合约范围、抵押折扣和可用时间。

### 🔑 3. 代币化 ETF — 记账方式变了，份额类别未必变

[SEC 工作人员函件](https://www.sec.gov/rules-regulations/no-action-interpretive-exemptive-letters/division-investment-management-staff-no-action-interpretive-letters/wt-tok-etf-response-121526)针对 WisdomTree 500 Digital ETF 的安排，同一类别份额可由不同方式登记。工作人员的立场与申请描述和条件绑定，不修改现行法律，也不是对所有类似产品的批准。

即使两种形式对应同一类份额，也不保证交易时段、报价深度或转换效率一致。能不能转换、谁能持有、何时成交，仍要分别看产品及交易安排。

### 🔑 4. ETF 周五转正 — 周末价格不能回答机构是否回流

[Farside](https://farside.co.uk/btc/) 记录周一至周四 BTC 现货 ETF 净流出合计 $915.0M，周五净流入 $12.6M，整周仍净流出约 $902.4M。

ETF 周度流量与持续交易的现金现货不是同一条时间序列。周日现货波动不能证明新的 ETF 资金流入；假期缩短交易周时，更要按美东交易日比较流量。

### 🔑 5. 家乐福内部汇款 — 企业资金调拨不等于零售收款

[家乐福公告](https://www.carrefour.com/sites/default/files/2026-12/Press%20Release%20-%20Carrefour%20completes%20its%20first%20international%20financial%20transfer%20using%20%20blockchain-based%20stablecoins.pdf)描述的是法国总部至亚洲子公司的一笔集团内部付款，涉及 Kyriba、Fipto 及 Circle 的美元稳定币。

这说明企业财资流程可以引入稳定币通道，但一次试点不足以比较完整成本，也不能推断消费者可用 USDC 结账。下一步看能否复用到更多走廊及常态化的财务对账。

## 市场脉搏

Coinbase 美元现货，截至北京时间 **12 月 21 日 05:00**。使用最后一根完整小时线收盘，与 24 小时前相同口径比较：

- **BTC**：$46,553.80（-0.86%）
- **ETH**：$1,543.74（-0.31%）
- **SOL**：$59.97（+0.18%）

ETF 最新完整交易日为美东 12 月 18 日，周末没有新的常规交易日；ETF 数据与币价截点不同。
