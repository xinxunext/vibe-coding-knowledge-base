---
title: 视频笔记｜Matt 的 AI Coding 全流程
source: Matt Pocock YouTube
original_url: https://www.youtube.com/watch?v=M6mYodf0dJM
author: Matt Pocock
published_at: 2026-07-16
collected_at: '2026-12-14T06:06:40Z'
updated_at: '2026-12-14'
content_type: video-note
tags:
- vibe-coding
- agent-architecture
verification_status: creator-description-checked
evidence_scope: 原视频链接与标题；作者配套仓库。未读字幕。
public_reproduction: link-only
---

# 视频笔记｜Matt 的 AI Coding 全流程

## 英文原稿与中文译文

- **英文原始资料**：[YouTube 原视频](https://www.youtube.com/watch?v=M6mYodf0dJM)。如原页提供 CC 或“显示文字稿”，可在原页查看。
- **收录状态**：已核到作者公开说明或章节，未核到视频字幕；下面仅列出回看索引。 未确认全文转载或翻译授权，不收录英文逐字稿或完整译文。以下是中文导读和独立练习，不是译文。
- [作者的 skills 仓库](https://github.com/mattpocock/skills)：作者配套资料，可独立核对，不等同于视频演示。

## 回看索引与证据范围

- 8:23｜流程概览；8:31｜按文档澄清
- 10:08｜规格转工单
- 13:51｜实现与评审

## 学习要点（我的提炼，不是字幕）

- 以能交接的工件为检查点：澄清形成决定和术语，拆单形成最小可测行为，评审对应完成证据。技能仓是独立对照，不是字幕，也不保证版本相同。

## 独立实操例子（非视频案例）

- 对入库追踪拆一张“导入清单后先列出不匹配项”的工单。把错番号和重复条目作为验收输入，留下一份新会话可重跑的测试记录。

## 关联阅读

- [[Matt Wayfinder｜决策票先于实施票]]
- 「半年回溯｜工程架构与自媒体」

## 可复用的检查清单（编者建议，不是视频陈述）

- **不要跳过形状确认**：简报只有一个目标，不自动意味着已有领域规则。按现有规格提问，区分用户确定的流程和仍需验证的假设。
- **规格转工单时保留证据**：每票包含负责边界、适用分支和一条能判错的验收断言；不要只拷贝一段提示词。
- **评审读证据链**：先看规格里的硬约束，再比对工单、diff 和可重复检查；未验证的路径列入待办而非“全部完成”。
