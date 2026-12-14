---
title: 视频章节｜Grok 团队如何用 Projects 重写 Agents Window
source: Grok 官方
source_id: W06
original_url: https://www.youtube.com/watch?v=UkbI8NI83zg
author: Grok 官方
published_at: '2026-12-06'
collected_at: '2026-12-14T06:22:38Z'
updated_at: '2026-12-14'
content_type: video-note
tags:
- history-backfill
- creator-ops
verification_status: video-caption-checked
public_reproduction: link-only
---

# 视频章节｜Grok 团队如何用 Projects 重写 Agents Window

## 英文原稿与中文译文

- **英文原始资料**：[YouTube 原视频](https://www.youtube.com/watch?v=UkbI8NI83zg)。如原页提供 CC 或“显示文字稿”，可在原页查看。
- **收录状态**：已核对公开字幕的部分时间段，不代表逐字核验全片。 未确认全文转载或翻译授权，不收录英文逐字稿或完整译文。以下是中文导读和独立练习，不是译文。
- 日期字段记录 YouTube 公开发布日期，不是原活动日。

## 回看索引与证据范围

- 3:13｜解释重写和性能背景；6:32–6:58 字幕抽样谈到运行层及减少渲染线程负担
- 7:33｜团队在同一 Project 中协作；14:13 字幕抽样提到把约束交给审查 Agent
- 17:23｜动态工作流与记忆；25:34｜共享任务、记忆与协调；27:21 字幕抽样涉及由协调角色启动不同环境的 Worker

## 学习要点（我的提炼，不是字幕）

- 区分界面响应、后台执行和项目协作的权限模型：共享记录能让执行者读取相同目标，但不自动授予执行者在任何环境写入或发布的权力。

## 独立实操例子（非视频案例）

- 把同一任务分给只读审查 Worker 和受限写入 Worker。验收：两者看到同一验收条件，只有写入 Worker 能写候选分支，任何 Worker 都不能直接发布。

## 关联阅读

- [[Grok Build｜Projects 的协调和执行不在同一角色]]
- 「半年回溯｜工程架构与自媒体」

## 可复用的检查清单（编者建议，不是视频陈述）

- **分离 UI 响应和任务状态**：演练关闭前端后再打开，由后端已保存的任务 ID 找回状态；若需要用户在线才能继续，就把它写入运行契约。
- **调度策略要可见**：对同类工作分别指定本地、远端和云端候选，比较数据可得性、权限和超时后的归属。调度层输出选址理由，而非只给一个完成标志。
- **控制输出形态**：Worker 留下证据与无法执行项，协调者负责合并冲突；测试两个 Worker 对同一约束给出矛盾答复时，系统会等待澄清而非任选其一。
