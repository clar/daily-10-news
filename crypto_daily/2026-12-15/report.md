# 加密日报 · 2026-12-15

## 今日焦点

> **数字资产财库 · 稳定币规则 · 链上借贷 · 钱包供应链隐私**
>
> - **Strategy 买币同时回购优先股**：新增 500 BTC，并用 3.072 亿美元回购 STRC。
> - **美国银行稳定币规则落地到文本**：FDIC 最终规则刊登，覆盖申请、运营与托管。
> - **链上贷款走进券商式界面**：Kraken Pro 上线 BTC 抵押借 USDC。
> - **钱包硬件不等于物流数据隔离**：Trezor 更新第三方物流事件，确认受影响客户 114,133 人。

---

## 热门新闻速览

| # | 标题 | 分类 | 要点 |
|---|---|---|---|
| 1 | [Strategy 新增 500 BTC](https://www.sec.gov/Archives/edgar/data/1050446/000119312526495265/mstr-20261214.htm) | 机构 | 12 月 7–13 日花费 2,380 万美元，均价 47,590 美元，累计持有 853,500 BTC。 |
| 2 | [Bitmine 持有 610.94 万 ETH](https://www.sec.gov/Archives/edgar/data/1829311/000149315226056596/ex99-1.htm) | 机构 | 截至美东 12 月 13 日 13:00，持有 6,109,405 ETH，其中 5,227,037 ETH 已质押；过去一周回购普通股约 1.21 亿美元。 |
| 3 | [FDIC 稳定币最终规则刊登](https://www.govinfo.gov/content/pkg/FR-2026-12-14/pdf/2026-25361.pdf#page=1) | 监管 | 规定受监管银行通过子公司申请发行支付稳定币，以及审慎、披露、托管和存款保险相关处理。 |
| 4 | [英国议会启动数字资产调查](https://committees.parliament.uk/committee/158/treasury-committee/news/219771/stablecoins-tokenisation-and-the-digital-pound-new-inquiry-on-digital-assets-in-financial-services-launches/) | 监管 | 下议院财政委员会把稳定币、证券代币化和数字英镑放在同一调查中，征集对机会与风险的证据。 |
| 5 | [Tether 发布 2026 年度冻结回顾](https://tether.io/news/tether-froze-more-than-3-7-billion-in-illicit-assets-in-2026-from-north-koreas-binance-hack-to-irans-sanctioned-wallets/) | 稳定币 | 按公司口径，年内冻结逾 37 亿美元；历史累计冻结逾 72 亿美元，约 12 亿美元通过重发行退还给失主及执法机构。 |
| 6 | [Kraken 推出 BTC 抵押 USDC 贷款](https://blog.kraken.com/product/borrow/introducing-onchain-borrow) | 采用 | Onchain Borrow 从 Kraken Pro 网页和移动端提供；抵押品仍受价格波动与清算约束。 |
| 7 | [Trezor 更新第三方物流数据泄露范围](https://trezor.io/blog/news/data-breach-at-trezor-shipping-partner-skladon) | 安全 | 两组数据合计影响 114,133 名客户；其中一组 10,169 人涉及姓名、联系方式、配送地址及订单信息。 |
| 8 | [SBI 与韩国 Kbank 签跨境支付合作基本协议](https://www.sbigroup.co.jp/news/2026/1214_16791.html) | 支付 | 双方就以稳定币跨境汇款和结算开展合作达成基本协议，不等于客户已经可以发起汇款。 |
| 9 | [CFTC 数字资产市场事先征询迎来截止日](https://www.govinfo.gov/content/pkg/FR-2026-10-13/html/2026-20888.htm) | 监管 | 公告将 12 月 14 日列为提交意见的最后日期；仍是规则制定前的征询，不是新规已实施。 |
| 10 | [Coinbase 三个美元现货交易对同刻截面](https://docs.cdp.coinbase.com/api-reference/exchange-api/rest-api/products/get-product-candles) | 行情 | [BTC](https://api.exchange.coinbase.com/products/BTC-USD/candles?granularity=60&start=2026-12-14T20:59:00Z&end=2026-12-14T21:01:00Z) $46,479.67（-3.00%）、[ETH](https://api.exchange.coinbase.com/products/ETH-USD/candles?granularity=60&start=2026-12-14T20:59:00Z&end=2026-12-14T21:01:00Z) $1,431.37（-3.10%）、[SOL](https://api.exchange.coinbase.com/products/SOL-USD/candles?granularity=60&start=2026-12-14T20:59:00Z&end=2026-12-14T21:01:00Z) $56.43（-2.57%）；北京时间 05:00 分钟开盘价、相对前一日同口径。 |

---

## 重点点评

### 1. Strategy 的股票融资，主要用途不是这次买币

8-K 披露，MSTR 普通股销售净所得中，3.072 亿美元用于 STRC 回购，2,380 万美元用于购买 BTC，3,390 万美元留作美元现金。数字信用证券回购授权上限从 40 亿美元提高到 50 亿美元，调整后剩余可用约 12.9 亿美元。授权是上限，不代表承诺全部执行。Bitmine 则在披露增加 ETH 持有的同时回购本公司普通股，两者的融资与回购对象不宜混为一谈。

### 2. 银行存款与支付稳定币，仍是两种不同的负债

FDIC 最终规则是银行发行与托管的合规框架，而非给消费者持有的稳定币统一上存款保险。读美国规则时要分别看发行主体、储备所放的存款及持币人本身；英国议会的动作则只是议题调查，并未拍板数字英镑路线。

### 3. 稳定币汇款与清算抵押，看落地对象而非名称

SBI 与 Kbank 披露的是跨境合作协议。香港方面，[HKCC 通函](https://www.hkex.com.hk/-/media/HKEX-Market/Services/Circulars-and-Notices/Participant-and-Members-Circulars/HKCC/2026/ce_HKCC_OEC_079_2026.pdf) 将 12 月 14 日列为批发 e-HKD 提前保证金服务启用日，面向现有衍生品盘后时段的合资格清算参与者，经参与银行办理。在已核对公开资料中，未见首日具体保证金付款的独立确认。这不是零售 e-HKD，也不是股票延长交易时段。

### 4. 订单信息泄露的直接风险是冒名联系

收件地址、订单时间和联系方式能让冒充客服的消息更像真的；物流订单记录不等于硬件钱包私钥已泄露。收到声称必须验证助记词或更换设备的联系，应从官方渠道自行核对，不要在链接里输入恢复词。另一个控制层面，Tether 的统计反映的是发行方冻结和重发的权限，累计冻结并不等于当年损失，也不等于全部资产已返还。

## 市场脉搏

北京时间 12 月 15 日 05:00（12 月 14 日 21:00 UTC），Coinbase 美元现货分钟开盘价：[BTC](https://api.exchange.coinbase.com/products/BTC-USD/candles?granularity=60&start=2026-12-14T20:59:00Z&end=2026-12-14T21:01:00Z) $46,479.67（-3.00%）、[ETH](https://api.exchange.coinbase.com/products/ETH-USD/candles?granularity=60&start=2026-12-14T20:59:00Z&end=2026-12-14T21:01:00Z) $1,431.37（-3.10%）、[SOL](https://api.exchange.coinbase.com/products/SOL-USD/candles?granularity=60&start=2026-12-14T20:59:00Z&end=2026-12-14T21:01:00Z) $56.43（-2.57%）。变化相对前一日同一时刻的分钟开盘价。这是单一交易所的可复核截面，并非全天收盘。

香港清算试点、英国议会调查及美国正式规则是不同阶段、不同对象的制度变化。ETF 口径单列：此截面不填尚未统一核实的美国周一现货 ETF 日终净流量。
