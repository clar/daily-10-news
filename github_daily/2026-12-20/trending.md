# GitHub Trending 日报 · 2026-12-20

## 今日焦点

> **三维人体建模 · 代码制作视频 · 本地数据工具**
>
> - **GNM** 位列榜首，官方页面显示新增 329 星；参数化头部支持编辑姿态与表情。
> - **Cinetic** 排第二，新增 1,319 星；可编辑代码和短片一起交付。
> - **Anarlog** 排第七，新增 598 星；会议笔记使用本地 SQLite，并支持多种转录方式。

---

## 今日热榜总览

| 排名 | 仓库 | 描述 | 语言 | 总星数 | 今日新增⭐ | Forks |
|---|---|---|---|---:|---:|---:|
| 1 | [google/GNM](https://github.com/google/GNM) | 参数化三维头部与表情模型 | Python | 2,810 | +329⭐ | 276 |
| 2 | [Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic) | 用代码制作动态设计与发布短片 | TypeScript | 5,142 | +1,319⭐ | 329 |
| 4 | [HiveForensics-AI/knolo-core](https://github.com/HiveForensics-AI/knolo-core) | 可版本化的代理知识包与证据检索 | JavaScript | 415 | +12⭐ | 268 |
| 5 | [mattpocock/skills](https://github.com/mattpocock/skills) | 软件工程实战代理技能 | Shell | 352,944 | +1,170⭐ | 29,924 |
| 6 | [commaai/openpilot](https://github.com/commaai/openpilot) | 开源驾驶辅助系统 | Python | 66,153 | +383⭐ | 11,635 |
| 7 | [fastrepl/anarlog](https://github.com/fastrepl/anarlog) | 本地优先的会议记录应用 | Rust | 11,029 | +598⭐ | 900 |
| 8 | [NVIDIA/physicsnemo](https://github.com/NVIDIA/physicsnemo) | 物理建模和训练部署框架 | Python | 4,089 | +305⭐ | 906 |
| 9 | [antirez/ds4](https://github.com/antirez/ds4) | DeepSeek 4 本地推理引擎 | C | 24,828 | +95⭐ | 2,447 |
| 12 | [immich-app/immich](https://github.com/immich-app/immich) | 自托管照片和视频管理 | TypeScript | 122,230 | +197⭐ | 7,953 |
| 13 | [google-gemini/gemini-skills](https://github.com/google-gemini/gemini-skills) | Gemini API 与 SDK 开发技能 | Python | 7,028 | +464⭐ | 714 |
| 14 | [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) | 个人交易研究代理框架 | Python | 40,624 | +241⭐ | 6,566 |

来源：[GitHub Trending 官方日榜](https://github.com/trending?since=daily)，北京时间 05:00 抓取。官方页列出 14 项，此处选录 11 项，保留原始名次。新增星数为页面显示值，并非北京时间零时以来的独立统计。

---

## 重点项目点评

### 🥇 [google/GNM](https://github.com/google/GNM) · 把三维头部做成可调模型

GNM Head 把身份形状、表情和头部姿态拆成可控参数，工具链还支持从单目图像或视频估计网格。对做动画或数字角色的团队，价值不只是一次生成效果，更是同一角色能否在连续镜头中保持形状一致，并且让动画师调整特定部位。项目技术报告早在 7 月已发布，此处是日榜快照，不是新模型发布日期。

### 🥈 [Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic) · 短片交付物也可以是代码

Cinetic v3 让编码代理参与写脚本、做动画、剪辑和检查导出。它与直接生成成片的区别是，项目保留了可以修改的源代码。重复发布时可以复用时间线，更换截图和文案；素材授权、画面节奏和小屏可读性仍需要实际检查。

### 📚 [HiveForensics-AI/knolo-core](https://github.com/HiveForensics-AI/knolo-core) · 让代理引用的资料有版本

项目把代理可用的知识打包为可携带的 Knowledge Image，允许按摘要固定版本并在本地挂载。团队因此可以核对两次运行是否读了同一份材料；可重现、可追踪的数据来源不代表模型结论正确。

### 📝 [fastrepl/anarlog](https://github.com/fastrepl/anarlog) · “本地优先”要分开看存储与处理

Anarlog 把笔记保存在本地 SQLite，并支持导出 Markdown；转录处理可选本机、本地服务器、自备 API 或可选云服务。它的取舍在于开放的数据出口和处理选择，不是所有配置都让音频留在设备上。部署前应确认录音同意和实际启用的处理路径。

## 生态观察

榜首来自可编辑的三维建模，另一边是可编辑的视频制作；代理知识包、会议笔记和自托管相册则各自强调可检查的数据出口。星数说明榜单关注度，不等同于生产可靠性或实际用户规模。
