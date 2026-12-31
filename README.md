# Milo Felix

**社会科学研究与 AI 工具实践**

中国传媒大学传播学学士，香港中文大学社会学硕士。  
我学传播学和社会学，也写软件——观察人与工具的真实摩擦，设计可控的 AI 工作流，让机器接住重复劳动，把关键取舍留给自己。

## 个人网站

**[Milo Felix · 作品与研究](https://milo-felix-portfolio.netlify.app/)** — 作品故事、交互样板、社会科学研究原文与经历脉络都在这里。

[作品](https://milo-felix-portfolio.netlify.app/work) · [研究](https://milo-felix-portfolio.netlify.app/study) · [简历](https://milo-felix-portfolio.netlify.app/resume)

这里只放可核验的源码与公开工作台。

## 核心仓库

六个核心仓库按方向列出：点仓库名看源码，点作品页看产品故事。

| 仓库 | 方向 | 解决什么问题 | 关键取舍 |
| --- | --- | --- | --- |
| [`Milo-Cut`](https://github.com/wish2333/Milo-Cut) · [作品页](https://milo-felix-portfolio.netlify.app/work/milo-cut) | 口播视频粗剪 | 3–5 小时网课口播粗剪要来回听音找点、反复返工 | 字幕绑定原片与停顿做文稿式粗剪；AI 只给删除/改字建议，确认后才写入时间轴 |
| [`native-infrastructure`](https://github.com/wish2333/native-infrastructure) · [作品页](https://milo-felix-portfolio.netlify.app/work/native-infrastructure) | AI-Native 工作台 | 多个 AI 工具规则割裂，展示仓与日常仓两套易错位 | 直接以真实工作根目录为公开主仓：白名单 `.gitignore`、双层技能登记表与代码级门禁隔离私有内容 |
| [`SocialSimuLLM`](https://github.com/wish2333/SocialSimuLLM) · [作品页](https://milo-felix-portfolio.netlify.app/work/socialsimullm) | 多智能体社会仿真 | 多智能体社会仿真实验难复现、过程难追踪 | 配置化批量运行、JSONL 逐轮日志、检查点恢复与回放；限时事件注入，共享基线派生对照分支 |
| [`ff-intelligent-mygo`](https://github.com/wish2333/ff-intelligent-mygo) · [作品页](https://milo-felix-portfolio.netlify.app/work/ff-intelligent-neo) | 视频批处理桌面工具 | 大批量、规格不一的视频批处理与失败重试 | Go + MyGo 单二进制：原生桌面 GUI 与面向 Agent 的无头 CLI 同体（替代旧版 [`neo`](https://github.com/wish2333/ff-intelligent-neo)） |
| [`sherpanote`](https://github.com/wish2333/sherpanote) · [作品页](https://milo-felix-portfolio.netlify.app/work/sherpanote) | 语音学习助手 | 离线语音模型转录课堂录音要等录完才出字，核对原话还得拖进度条 | 本地优先：VAD 按停顿切段，离线模型也能边转边读；点转录句即可回听原声 |
| [`Milo-isLearning`](https://github.com/wish2333/Milo-isLearning) · [作品页](https://milo-felix-portfolio.netlify.app/work/milo-islearning) | 主动回忆学习 | Markdown 笔记难以转化为长期主动回忆 | 把笔记编译为阶梯练习与 FSRS 间隔复习；“蒙对”单独标记，不抬高掌握度 |

### 作品页预览

| [Milo-Cut](https://milo-felix-portfolio.netlify.app/work/milo-cut) | [SocialSimuLLM](https://milo-felix-portfolio.netlify.app/work/socialsimullm) |
| --- | --- |
| [![Milo-Cut 作品页](assets/milo-cut.png)](https://milo-felix-portfolio.netlify.app/work/milo-cut) | [![SocialSimuLLM 作品页](assets/socialsimullm.png)](https://milo-felix-portfolio.netlify.app/work/socialsimullm) |

## 其他公开仓与归档

- [`PyWebVue`](https://github.com/wish2333/PyWebVue)：基于 pywebview 的 Python + Vue 本地桌面开发框架，支撑 `Milo-Cut` 与 `sherpanote`。
- [`dsh-superagent-wish`](https://github.com/wish2333/dsh-superagent-wish)：DeepSeek Harness 个人总控预设，Partner 按工作单元派发 Worker，Secretary 分诊文件与定时事件。
- [`Paraformer-SDK`](https://github.com/wish2333/Paraformer-SDK)（已归档）：基于阿里云 DashScope 的语音识别 SDK，支持多格式音频转写、热词、说话人分离与 SRT 导出。
- [`VidExtConcat`](https://github.com/wish2333/VidExtConcat)（已归档）：2024 年处理网课片头片尾时的早期工具，也是开始写软件的起点。
- [`ff-intelligent-neo`](https://github.com/wish2333/ff-intelligent-neo)（已归档）：上一代 Python + Vue 实现，由 `ff-intelligent-mygo` 接替；保留供历史 Release 访问。
