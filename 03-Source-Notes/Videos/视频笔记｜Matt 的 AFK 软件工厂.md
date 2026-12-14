---
title: 视频笔记｜Matt 的 AFK 软件工厂
source: Matt Pocock YouTube
original_url: https://www.youtube.com/watch?v=E5-QK3CDVQM
author: Matt Pocock
published_at: null
collected_at: '2026-12-14T06:06:40Z'
updated_at: '2026-12-14'
content_type: video-note
tags:
- vibe-coding
- agent-architecture
verification_status: companion-verified-no-caption
evidence_scope: 视频索引元数据与作者配套仓库。未读字幕。
public_reproduction: link-only
---

# 视频笔记｜Matt 的 AFK 软件工厂

## 英文原稿与中文译文

- **英文原始资料**：[YouTube 原视频](https://www.youtube.com/watch?v=E5-QK3CDVQM)。如原页提供 CC 或“显示文字稿”，可在原页查看。
- **收录状态**：只核到视频索引和作者配套仓；没有核到可引用章节、字幕或英文原稿。 未确认全文转载或翻译授权，不收录英文逐字稿或完整译文。以下是中文导读和独立练习，不是译文。
- [作者的 Sandcastle 文档](https://github.com/mattpocock/sandcastle)：作者配套资料，可独立核对，不等同于视频演示。

## 回看索引与证据范围

- 原片索引｜标题可定位，未核章节或字幕
- 配套 Sandcastle（非视频）｜TypeScript 编排入口能分别配置 Agent、沙盒和 Git 策略
- 不要将配套仓当前能力记成视频演示；视频录制版本未对比

## 学习要点（我的提炼，不是字幕）

- 给无人值守流程设两层约束：运行环境限制可接触的资源，Git 策略限制变更落点；合入、部署、密钥和人工验收另设边界。

## 独立实操例子（非视频案例）

- 在临时仓派一个只改 README 的工单。回执要含起点 SHA、候选分支、任务、检查结果与失败原因；测试失败收口到待审状态，不允许直接推 main。

## 关联阅读

- [[Matt Sandcastle｜沙盒和 Git 收口是两回事]]

## 可复用的检查清单（编者建议，不是视频陈述）

- **用专用试点测无人值守**：把数据、环境、可编辑目录和时间上限写成前置条件。不具备隔离和费用告警，就不要直接在正式仓库夜跑。
- **检查提交归属**：想验证的是任务改动能落到可审候选分支，原 checkout 不被覆盖；“Agent 完成”没有仓库证据时不算通过。
- **模拟超时和退出**：要求输出开始提交、可恢复工件、未完成范围和清理状态。以上由配套仓与独立验收思路引出，不声称视频中演示过。
