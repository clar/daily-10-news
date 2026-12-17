# Hacker News 日报 · 2026-12-18

## 今日焦点

> 开放权重模型、桌面应用运行时、高压超导。Mistral 5 引发部署与许可讨论；OpenCode 放弃 Electron；高压氢化物实验的亮点在于可重复性。

## 今日热榜总览

| 排名 | 标题 | 描述 | 分数 | 评论数 |
|---|---|---|---:|---:|
| 1 | [Mistral 5 Nano and Flash](https://news.ycombinator.com/item?id=50940325) | 两款开放权重预览，许可有条件 | 426 | 164 |
| 2 | [加拿大 C-22 法案引发隐私争论](https://news.ycombinator.com/item?id=50936183) | 法案已获御准，标题观点不等于官方结论 | 997 | 273 |
| 3 | [Goodbye Electron: Native desktop and web on Rune](https://news.ycombinator.com/item?id=50936753) | OpenCode 改用 Rust 与 Rune | 667 | 361 |
| 8 | [高压氢化物在接近冰点时呈现超导证据](https://news.ycombinator.com/item?id=50927911) | 不是常压超导 | 49 | 51 |
| 9 | [Mojo v1.3.0](https://news.ycombinator.com/item?id=50940786) | 语言工具链发布新版 | 38 | 10 |
| 10 | [Ask HN：公司账单邮箱被停用](https://news.ycombinator.com/item?id=50936177) | 作者陈述的个案 | 521 | 199 |
| 11 | [Go 1.28 Release Candidate](https://news.ycombinator.com/item?id=50938897) | Go 进入候选版阶段 | 105 | 49 |
| 12 | [为散光用户调整编程字体](https://news.ycombinator.com/item?id=50926093) | 从辨识度而非字形风格出发 | 113 | 40 |
| 13 | [Internet Friends](https://news.ycombinator.com/item?id=50924121) | xkcd 漫画引发网友话题 | 1015 | 217 |
| 16 | [Sergey Brin’s remaking of Google](https://news.ycombinator.com/item?id=50933214) | 讨论 Brin 对 Google 的影响 | 34 | 14 |
| 17 | [BX3D Engine for NES](https://news.ycombinator.com/item?id=50935913) | 面向 NES 的 3D 引擎 | 20 | 0 |
| 18 | [Bumbition](https://news.ycombinator.com/item?id=50932152) | 关于目标与职业路径的随笔 | 68 | 43 |
| 19 | [英国上议院改革讨论](https://news.ycombinator.com/item?id=50934614) | 围绕民选第二议院的构想 | 91 | 85 |
| 20 | [USB Lidar](https://news.ycombinator.com/item?id=50937027) | USB 测距与惯性测量配件 | 148 | 41 |
| 22 | [WebKit Features for Safari 27.3](https://news.ycombinator.com/item?id=50938459) | WebKit 团队发布特性说明 | 71 | 47 |
| 24 | [Crickets: Messages over Sound](https://news.ycombinator.com/item?id=50931295) | 探索通过声音传递消息 | 10 | 0 |
| 25 | [Pixel art for an incompetent artist](https://news.ycombinator.com/item?id=50890124) | 非专业画师学习像素画 | 167 | 102 |
| 26 | [Apple IIe ROM 的洁净室重实现](https://news.ycombinator.com/item?id=50936289) | 项目自述采用 MIT 许可 | 10 | 2 |

来源：[Hacker News 官方首页](https://news.ycombinator.com/)，北京时间 05:00 后采样；分数与评论动态变化，保留原始名次并省略部分条目。

## 重点讨论点评

### 🥇 Mistral 5 Nano and Flash：激活参数不是显存占用

[Mistral 公告](https://mistral.ai/news/mistral-5/)称，Nano 总参数 950 亿、激活 70 亿，Flash 总参数 4,220 亿、激活 240 亿。两者仍在预览，权重采用有商业使用条件的修改版 MIT 许可。实际部署要分别核对总权重装载、上下文缓存和吞吐量。

### 🥈 OpenCode 改用 Rune：启动更轻，兼容性仍需验证

[OpenCode 更新日志](https://opencode.ai/changelog/v2.6.0)称 2.6 改用 Rust 与 Rune，不再在启动时加载 Chromium。厂商报告的启动和资源占用不代表所有设备。对迁移者，窗口恢复、插件兼容和更新可靠性同样值得测。

### 🥉 高压氢化物接近冰点：近的是温度，不是使用条件

[马普化学研究所](https://www.mpic.de/6132695/superconductivity-in-high-pressure-hydrides)介绍 12 月 16 日发表的实验：高压下镧钪氢样品超导起始接近 270 K，改进样品制备后可重复观测相关信号。样品有多个晶相，具体由哪一相造成尚未厘清；不代表已经实现常压超导。

### 🏅 加拿大 C-22：法案状态与评论者的判断要分开

[加拿大议会记录](https://www.parl.ca/legisinfo/en/bill/45-1/c-22)显示该法案于 12 月 16 日获御准。评论标题的判断不代表官方结论，也不能从获御准推定所有义务同日生效。

## 社区脉搏

今天的三个热门议题都提醒读者别把一个数字当作完整结论：激活参数不代表部署内存，启动提速不代表所有平台兼容，接近冰点也没有消除高压条件。
