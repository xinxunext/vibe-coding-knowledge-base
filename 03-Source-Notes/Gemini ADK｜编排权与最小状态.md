---
title: Gemini ADK｜编排权与最小状态
source: Google Gemini 官方
original_url: https://developers.googleblog.com/en/why-we-built-adk-20/
author: Google Developers Blog
published_at: null
collected_at: '2026-12-14T06:06:40Z'
updated_at: '2026-12-14T06:06:40Z'
content_type: source-note
tags:
- vibe-coding
- agent-architecture
verification_status: primary-source-checked
---

# Gemini ADK｜编排权与最小状态

[Google ADK 2.0 工程文](https://developers.googleblog.com/en/why-we-built-adk-20/) 主张将确定性的执行控制和模型判断解耦，节点间只传必要的状态。可转化成两层：工作流拥有分支、停止、恢复的决定权；Agent 生成候选结论和解释，不独自决定越过审批。

实现建议：每个节点输入输出都带 schema 版本，只传来源 ID、草稿版本与待审状态，默认不继承长对话。先测「没证据的候选不会出稿」「重复审批不导致第二次发布」。这是设计提案，未运行 ADK。见 [[自媒体内容工厂｜素材、证据与发布闸门]]。
