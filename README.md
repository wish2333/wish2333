# Milo Felix

中国传媒大学传播学学士，香港中文大学社会学硕士在读。  
我学传播学和社会学，也写软件——观察人与工具的真实摩擦，设计可控的 AI 工作流，让机器接住重复劳动，把关键取舍留给自己。

完整的作品故事、交互样板、社会科学研究原文与经历脉络在个人网站：  
**[Milo Felix · 作品与研究](https://milo-felix-portfolio.netlify.app/)**

这里只放可核验的源码与公开工作台。

## 核心仓库

| 仓库 | 解决什么问题 | 关键取舍 |
| --- | --- | --- |
| [`Milo-Cut`](https://github.com/wish2333/Milo-Cut) | 3–5 小时网课口播粗剪听音找点、反复返工 | 以字幕绑定原片与停顿做文稿式粗剪，解耦 AI 改字与时间轴裁剪 |
| [`native-infrastructure`](https://github.com/wish2333/native-infrastructure) | 多 AI 工具规则割裂、展示仓与日常仓易错位 | 单仓运行、公私双层隔离，用白名单与自动门禁把日常规则直接开源 |
| [`SocialSimuLLM`](https://github.com/wish2333/SocialSimuLLM) | 社会科学信息扩散实验无法在现实中重来 | 状态快照分叉、事件注入与逐轮日志回放，拆分“收到 / 查阅 / 采用”三层核对 |
| [`ff-intelligent-mygo`](https://github.com/wish2333/ff-intelligent-mygo) | 大批量规格不一的视频批处理与失败重试 | Go + MyGo 单二进制，同时提供桌面 GUI 与面向 Agent 的无头 CLI（替代旧版 [`neo`](https://github.com/wish2333/ff-intelligent-neo)） |
| [`sherpanote`](https://github.com/wish2333/sherpanote) | 课堂录音离线转录后难以边录边读与定位回听 | 本地优先、按 VAD 停顿切段，转录一段即可读一段 |
| [`Milo-isLearning`](https://github.com/wish2333/Milo-isLearning) | Markdown 笔记难以转化为长期主动回忆 | 将笔记编译为阶梯练习与间隔复习模块，单独记录“蒙对”题目 |

## 其他公开仓与归档

- [`PyWebVue`](https://github.com/wish2333/PyWebVue)：基于 pywebview 的 Python + Vue 本地桌面开发框架，支撑 `Milo-Cut` 与 `sherpanote`。
- [`VidExtConcat`](https://github.com/wish2333/VidExtConcat)（已归档）：2024 年处理网课片头片尾时的早期工具，也是开始写软件的起点。
- [`ff-intelligent-neo`](https://github.com/wish2333/ff-intelligent-neo)（已归档）：上一代 Python + Vue 版本，保留供历史 Release 访问。
