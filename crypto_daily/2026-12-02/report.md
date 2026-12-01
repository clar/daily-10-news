# 加密日报｜2026-12-02

> 上海时间 05:00 版（12 月 1 日 21:00 UTC 截稿）。币价为 Coinbase Exchange 截点附近的同口径报价；ETF 以美国交易日计。

## 今日焦点

> **BTC 回到 $60,000 上方 · 11 月 BTC ETF 净流出约 $6.20B · Cosmos Hub 恢复出块 · 以太坊确认 Bogotá 开发网范围**
>
> - **BTC 约 $60,418，24 小时涨 3.77%。** 12 月开局反弹；Farside 补齐的 11 月 30 日数据则显示现货 BTC ETF 净流出 $423.5M。
> - **Cosmos Hub 暂停约 12 小时后恢复。** 这是 Cosmos Hub 自身的安全维护，不是所有 Cosmos 生态链停机。
> - **Bogotá devnet-3 采用未聚合的后量子证明。** EIP-7979 未纳入本轮测试，部署日待定。
> - **莫斯科交易所开始 BTC、ETH、USDT 交易。** 这是交易所的启动公告，不是重述先前计划。

---

## 热门新闻速览

| # | 标题 | 分类 | 要点 |
|---|------|------|------|
| 1 | **美国现货 BTC ETF 11 月净流出约 $6.20B** | 机构 | Farside 补齐 11 月 30 日：BTC ETF 净流出 $423.5M（IBIT $410.0M），ETH ETF 净流出 $130.7M。月合计为日表求和。[BTC](https://farside.co.uk/btc/) · [ETH](https://farside.co.uk/eth/) · [月度汇总](https://satoshinakamoto.tv/flows) |
| 2 | **Cosmos Hub 恢复出块** | 安全 | 11 月 30 日 22:51 UTC 暂停，12 月 1 日约 11:05 UTC 恢复。暂停用于部署安全修复；恢复出块不意味着服务商同时恢复充提。[网络时间线](https://chainreport.co/network-desk/chain/cosmos-hub/) · [服务状态](https://status.bitgo.com/) |
| 3 | **以太坊 Bogotá devnet-3 确认测试范围** | 技术 | EIP-8141 的 PROOF 帧先用未聚合 leanSPHINCS；EIP-7979 未纳入，EIP-8288 聚合另行测试，部署日待定。[规范](https://notes.ethereum.org/@ethpandaops/bogota-devnet-3) |
| 4 | **莫斯科交易所开办数字货币交易** | 采用 | 官方确认 12 月 1 日 09:00 莫斯科时间开启 BTC、ETH、USDT 交易，提供当日、次日及掉期安排。交易开通不代表所有客户均获准使用。[官方公告](https://www.moex.com/n106525) |
| 5 | **Zcash NU7.1 咨询结果陆续公布** | 生态 | ZCAP 有 146 人投票，72.4% 的该题答卷支持目标出块间隔从 25 秒减至 20 秒。这是顾问组意见，不是网络激活。[基金会](https://zfnd.org/zcap-polling-results-nu7-1/) · [汇总](https://forum.zcashcommunity.com/t/nu7-1-polling-results/59819) |
| 6 | **币安三项港股相关 bStocks 进入交易窗口** | 采用 | 腾讯、MiniMax、智谱相关的三项按公告于 12 月 1 日 05:00 UTC 开放。bStocks 是代币化证券凭证，并非直接持股。[公告](https://www.binance.com/en/support/announcement/detail/f0af5f4dd2864cd288b8b74ce01952f5) |
| 7 | **TMTG 回购 $883.5M 可转债，部分用 BTC 抵押融资** | 机构 | 发行人披露约 $450M 新融资由 BTC 担保，其余使用账上现金，原票据已无未偿余额。[SEC 附件](https://www.sec.gov/Archives/edgar/data/1849635/000143774926038459/ex_1051936.htm) |
| 8 | **美国参院委员会推进两名 CFTC 委员提名** | 监管 | 农业委员会推进 Nathan Anonick、Matthew Rowland 两项提名，下一关是参议院全体表决。[委员会](https://www.agriculture.senate.gov/newsroom/rep/press/release/senate-ag-committee-advances-cftc-nominees) |
| 9 | **Mercado Bitcoin 分步恢复交易服务** | 行业 | 12 月 1 日的报道显示，主要 12 种资产在恢复范围内；向外部钱包提款仍暂停。[恢复进度](https://observatorioblockchain.com/en/crypto/mercado-bitcoin-reanuda-trading-retiros-externos/) |
| 10 | **BTC 回到 $60,000 上方** | 行情 | Coinbase Exchange 21:00 UTC 时段开盘报 $60,417.54，较前一天同刻 +3.77%。[交易所行情](https://api.exchange.coinbase.com/products/BTC-USD/candles?start=2026-11-30T20:55:00Z&end=2026-12-01T21:00:00Z&granularity=900) |

---

## 重点点评

### 🔑 1. 反弹不等于 ETF 资金已经回流

11 月最后一个美国交易日，现货 BTC ETF 净流出 $423.5M，IBIT 一只基金贡献 $410.0M；ETH ETF 同日净流出 $130.7M。按 Farside 日表求和，BTC ETF 11 月约净流出 $6.20B。

12 月 1 日 BTC 回到 $60,000 上方与前一交易日 ETF 流量并不矛盾。两者不是同一时间窗口，份额申赎也不等同于同一时点的现货成交。要判断资金面是否变了，应等 12 月 1 日各基金报数齐全。

### 🔑 2. Cosmos Hub 恢复后，还要区分出块与充提恢复

这次事件是验证者协调的安全修复，不能据此推断 Cosmos 生态独立链同步停机，也不能把未公开的问题写成已发生资金损失。

链开始生成新块说明出块恢复。交易所、钱包或跨链服务何时恢复，仍取决于各自的基础设施和风控流程。

### 🔑 3. Bogotá 测试范围确定，不代表主网升级内容敲定

上一期报道了 ACDT #105 的议程。本期 [公开规范](https://notes.ethereum.org/@ethpandaops/bogota-devnet-3) 给出结果：选用 EIP-8141 的 PROOF 帧，先用未聚合 leanSPHINCS；EIP-7979 不进本轮。EIP-8288 留给后续实验，先测区块构建者聚合，再加上内存池聚合。EIP-8298 的改进也纳入本轮，TCREATE 推迟到 devnet-4。

这为后续比较提供一个未聚合基准。证明占用的数据字节、传播延时与验证耗时应分开测量；本轮没有数据支持钱包或 Rollup 已经能节省多少费用。规范也未宣布部署日或主网激活日。

### 🔑 4. Zcash：多组意见不直接决定升级

ZCAP 参与者中，在回答出块间隔问题的答卷里，72.4% 支持在安全可行的条件下把目标从 25 秒降到 20 秒。各组投票的计票单位、参与者都不同，不能把顾问组百分比称为全网意见。

出块目标也不等于每笔交易在 20 秒后最终确认。下一步看组织者汇总及工程团队能否对规范和激活日期达成一致。

### 🔑 5. 港股代币凭证：有价格敞口，不等于直接持股

币安此前发布的是面向合资格用户的港股直接交易入口；此次进入交易窗口的是相关 bStocks。直接股权、代币凭证的二级流动性以及转换或赎回条件，应分别看。

有用的核对项是发行文件所列权利、客户资格，以及停牌、公司行动和转换时的实际处理方式。

## 市场脉搏

- **BTC $60,417.54（24h +3.77%）｜ETH $1,684.18（+3.45%）｜SOL $73.57（+4.16%）。** Coinbase Exchange 15 分钟 K 线中，取 11 月 30 日与 12 月 1 日 21:00 UTC 时段的开盘价计算，不是跨平台综合报价。[BTC](https://api.exchange.coinbase.com/products/BTC-USD/candles?start=2026-11-30T20:55:00Z&end=2026-12-01T21:00:00Z&granularity=900) · [ETH](https://api.exchange.coinbase.com/products/ETH-USD/candles?start=2026-11-30T20:55:00Z&end=2026-12-01T21:00:00Z&granularity=900) · [SOL](https://api.exchange.coinbase.com/products/SOL-USD/candles?start=2026-11-30T20:55:00Z&end=2026-12-01T21:00:00Z&granularity=900)
- **资金面：** 11 月 30 日 ETF 流量已汇总，12 月 1 日美国交易日的全表在截点未确认，空白不当作零。
