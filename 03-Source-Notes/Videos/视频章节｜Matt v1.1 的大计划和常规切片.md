---
title: 视频章节｜Matt v1.1 的大计划和常规切片
source: Matt Pocock YouTube
source_id: W02
original_url: https://www.youtube.com/watch?v=A8mokin_YOs
author: Matt Pocock
published_at: '2026-07-08'
collected_at: '2026-12-14T06:22:38Z'
updated_at: '2026-12-14'
content_type: video-note
tags:
- history-backfill
- creator-ops
verification_status: creator-description-checked
public_reproduction: link-only
---

# 视频章节｜Matt v1.1 的大计划和常规切片

## 英文原稿与中文译文

- **英文原始资料**：[YouTube 原视频](https://www.youtube.com/watch?v=A8mokin_YOs)。如原页提供 CC 或“显示文字稿”，可在原页查看。
- **收录状态**：已核到作者公开说明或章节，未核到视频字幕；下面仅列出回看索引。 未确认全文转载或翻译授权，不收录英文逐字稿或完整译文。以下是中文导读和独立练习，不是译文。

## 回看索引与证据范围

- 4:06｜开发主流程
- 6:45｜评审与重构信号
- 7:52｜Wayfinder；11:21｜调研和原型

## 学习要点（我的提炼，不是字幕）

- 先找不确定性，再决定要写完整计划还是做一个薄而完整的切片。跨权限或数据迁移的切片先锁定契约；明确的小改动不必为了使用工作流而增加审批层。

## 独立实操例子（非视频案例）

- 新表格先做一个只读查询端到端切片，先验证筛选和空状态；导出权限或数据迁移另开决策。测试以一个行为贯穿，而不是以后端、前端各完成一半为进度。

## 关联阅读

- 「半年回溯｜工程架构与自媒体」

## 可复用的检查清单（编者建议，不是视频陈述）

- **把大计划做成小步**：先列必须守住的契约，再切可独立证明的最小行为，一次切片不应靠下一切片才能证明有效。
- **区分执行顺序与业务依赖**：两个小步可并行的前提是它们不争用同一状态或先决设计，不是两个 Agent 都空闲。
- **回收证据而非提示词**：每片留变更记录、基线和断言，再在组合分支作跨片验证。这里是用视频章节练习，不代表作者已经执行这些测试。
