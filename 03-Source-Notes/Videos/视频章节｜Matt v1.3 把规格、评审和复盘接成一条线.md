---
title: 视频章节｜Matt v1.3 把规格、评审和复盘接成一条线
source: Matt Pocock YouTube
source_id: W02
original_url: https://www.youtube.com/watch?v=BsJGo1wFTvQ
author: Matt Pocock
published_at: '2026-10-05'
collected_at: '2026-12-14T06:22:38Z'
updated_at: '2026-12-14'
content_type: video-note
tags:
- history-backfill
- creator-ops
verification_status: creator-description-checked
public_reproduction: link-only
---

# 视频章节｜Matt v1.3 把规格、评审和复盘接成一条线

## 英文原稿与中文译文

- **英文原始资料**：[YouTube 原视频](https://www.youtube.com/watch?v=BsJGo1wFTvQ)。如原页提供 CC 或“显示文字稿”，可在原页查看。
- **收录状态**：已核到作者公开说明或章节，未核到视频字幕；下面仅列出回看索引。 未确认全文转载或翻译授权，不收录英文逐字稿或完整译文。以下是中文导读和独立练习，不是译文。

## 回看索引与证据范围

- 0:25｜按规格实施
- 4:54｜PR；8:10｜术语表迁移
- 9:37｜复盘

## 学习要点（我的提炼，不是字幕）

- 在 PR 中链接规格版本、被检验的行为和回归证据。把复盘所得分成一次性问题与治理改进；只有高复发风险的规则才写入公共入口，并配套一条回归。

## 独立实操例子（非视频案例）

- PR 验收“撤销恢复同次编辑，手工重加显示空值”。如果两次评审都漏掉手工重加，把该反例加入共用检查，而不是泛化为“全量测试”。

## 关联阅读

- [[Matt skills｜规格并行实现最后要收口到集成分支]]
- 「半年回溯｜工程架构与自媒体」

## 可复用的检查清单（编者建议，不是视频陈述）

- **让规格给出可验行为**：输入类型、结果、旧路径以及失败后是否重试都要有判据，否则 review 无法判断“接近完成”的补丁。
- **把 review 发现按类型归因**：固定错误交给检查；跨文件取舍让审核者把理由回填到 ADR 或规格。别把所有反馈塞进全局提示词。
- **让复盘产出验收修订**：选一个曾溜过评审的反例，增加一条最小断言并跑过正确与错误样本，下一次再验证遗漏是否减少。
