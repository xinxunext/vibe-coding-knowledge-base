---
title: Claude Code｜40 万会话中的决策分工与观测边界
source: Anthropic Claude 官方
source_id: W07
original_url: https://www.anthropic.com/research/claude-code-expertise
author: Anthropic Claude 官方
published_at: '2026-06-16'
collected_at: '2026-12-14T06:22:38Z'
updated_at: '2026-12-14T06:22:38Z'
content_type: source-note
tags:
- history-backfill
- agent-architecture
verification_status: dated-primary
---

# Claude Code｜40 万会话中的决策分工与观测边界

[原始证据](https://www.anthropic.com/research/claude-code-expertise)

这是隐私保护的交互会话研究；作者发现在典型会话中，人更常决定做什么，Claude 更多决定怎么执行。研究看不到真实业务结果，不能把会话完成判定等同上生产。可据此测试 Bot 让人决定范围、约束和验收，Worker 决定实现细节，最终拿独立结果。

**核验边界：** 原始正文已核对，未独立运行；技术建议不等同发布时的所有功能。

关联：「半年回溯｜工程架构与自媒体」
