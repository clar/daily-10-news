# 加密日报 · 2026-12-16

## 今日焦点

> **Hoodi 分叉 · 现货与 ETF 口径 · 代币化证券 · 稳定币监管**
>
> - Hoodi 测试网上，分叉后的区块 4595720 已出块并被最终确认；这不是主网升级。
> - Coinbase 同时点 BTC、ETH、SOL 分别较前日低 2.40%、2.04%、1.19%。
> - SEC 工作人员就 WisdomTree 拟发行代币化 ETF 份额提供有条件的不执法立场。
> - 英格兰银行保留单个系统性英镑稳定币 400 亿英镑的临时发行总量上限。

采编窗口截至北京时间 12 月 16 日 05:00（12 月 15 日 21:00 UTC）；测试网状态为截稿后核验。

## 热门新闻速览

| # | 标题 | 分类 | 要点 |
|---|---|---|---|
| 1 | [Hoodi 测试网 Glamsterdam 分叉后区块已最终确认](https://ethereum-hoodi-beacon-api.publicnode.com/eth/v2/beacon/blocks/4595720) | 技术 | slot 4595720 返回共识版本 Gloas、finalized 为 true；[原计划](https://blog.ethereum.org/2026/12/01/glamsterdam-hoodi-reschedule)于 19:12:24 UTC 在测试网生效。 |
| 2 | [Coinbase 美元现货截面](https://docs.cdp.coinbase.com/api-reference/exchange-api/rest-api/products/get-product-candles) | 行情 | 21:00 UTC 分钟开盘：BTC $45,364.33（−2.40%），ETH $1,402.17（−2.04%），SOL $55.76（−1.19%）；较前一日 21:00 UTC。 |
| 3 | [Farside：12 月 14 日美股交易日 BTC 现货 ETF 净流出](https://farside.co.uk/bitcoin-etf-flow-all-data/) | 机构 | 汇总净流出 2.890 亿美元；12 月 15 日的数据截稿时未齐，不能把占位零值当成实际零流量。 |
| 4 | [WisdomTree 代币化 ETF 获工作人员不执法函](https://www.sec.gov/rules-regulations/no-action-interpretive-exemptive-letters/division-investment-management-staff-no-action-interpretive-letters/wt-tok-etf-response-121526) | 监管 | WisdomTree 500 Digital ETF 拟让部分份额由链上代币表示；立场限于申请描述的结构和条件，非全行业通行许可。 |
| 5 | [英格兰银行发布系统性英镑稳定币最终政策](https://www.bankofengland.co.uk/paper/2026/ps/final-sterling-denominated-systemic-stablecoins-ps-and-code-of-practice) | 监管 | 保留每产品最初 400 亿英镑发行总量上限；完整赎回请求通常须在 24 小时内完成，存在特定例外。 |
| 6 | [ESMA 提醒投资者核验加密服务商](https://www.esma.europa.eu/press-news/esma-news/esma-calls-investors-check-status-their-crypto-providers) | 监管 | 12 月 15 日发布风险提醒，重点是未获授权服务商的客户保障；不代表 MiCA 过渡期今天才结束。 |
| 7 | [法国央行与 Euroclear 推出代币化短票据基础设施](https://www.banque-france.fr/en/press-release/banque-de-france-and-euroclear-bring-tokenised-commercial-paper-market) | 采用 | 启用针对可转让欧洲商业票据 NEU CP 的运营基础设施；不等于普通投资者能在公共链买卖。 |
| 8 | [Circle 公布敏感密钥抗量子时间目标](https://www.circle.com/blog/circles-post-quantum-readiness-targets) | 技术 | 把 2027 年 3 月 31 日设为最敏感密钥的准备目标，涵盖关键管理、铸币及托管；不是所有链上 USDC 已迁移。 |
| 9 | [Upbit 上架 BNB 交易对](https://www.aicoin.com/en/news-flash/3246447) | 交易所 | 公告列韩元、BTC、USDT 三个交易对；[Upbit 市场接口](https://api.upbit.com/v1/market/all)已列出三者，不代表盘口深度一致。 |
| 10 | [美国 OCC 开放支付稳定币牌照申请](https://www.occ.gov/news-issuances/news-releases/2026/nr-occ-2026-115.html) | 监管 | 申请窗口是发行商进入监管流程的步骤，不等于监管部门已经批准某家机构或开通新的零售出金通道。 |

## 重点点评

### 1. Hoodi 先确认发生了什么，再谈升级成功

共识端接口显示，分叉边界之后的区块已经出块并最终确认，同行节点状态的最终确认检查点已跨过分叉 epoch 143616。足以证实这不是一则仍停留在日历上的测试网预告，却不能代替客户端一致性、长期参与率或应用兼容性检查。按分叉时间推算，[主网验证计划](https://github.com/ethereum/pm/blob/master/glamsterdam-mainnet-plan.md#upgrade-verification-post-upgrade)中的 32 epoch 观测尺度约到北京时间 06:37，晚于本期截稿；这是主网方案用的尺度，不是 Hoodi 承诺。不要把测试成功外推为主网已生效或日期已锁定。

### 2. 不执法函与实际可交易是两层证据

WisdomTree 的设计将传统份额和链上表示放在同一基金中；工作人员的立场基于具体申请材料，并不表示任意钱包或交易场所可接入，也不等于产品已经挂牌。法国短票据项目则宣布其基础设施启用。一个是拟议产品的监管处理，一个是机构票据市场的运营进度，不能用同一个“上线”概括。

### 3. 英国发行限制不是钱包转账额度

400 亿英镑是单个被认定为系统性的英镑稳定币的临时发行总额限制，而非个人或商户单笔支付限制。美国 OCC 的新闻是可以提交申请，作用于发行商准入。两条消息分别涉及不同司法辖区、产品范围与流程，不是全球统一的稳定币规则。

### 4. 抗量子路线图先分清谁的密钥

Circle 给日期的是其能优先处理的高价值控制密钥。用户钱包与底层网络支持原生抗量子签名是另一环；公司提出向全量 USDC 迁移的目标，不意味着各网络已完成部署或持币人现在需要动作。

## 市场脉搏

Coinbase BTC-USD、ETH-USD、SOL-USD 使用同一 21:00 UTC 分钟的开盘字段，基准为前日 $46,479.67、$1,431.37、$56.43。ETF 数字只对应最近有完整数据的美国交易日单独列示，与 24 小时跨日现货变化不是同一时期，不能仅凭这两组数据归因。
