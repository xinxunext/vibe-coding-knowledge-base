---
title: "Effective harnesses for long-running agents"
source: "Anthropic"
original_url: "https://www.anthropic.com/research/effective-harnesses-for-long-running-agents"
author: "Anthropic"
published_at: "2025-11-26"
collected_at: "2026-12-11T03:10:26Z"
updated_at: "2026-12-11T03:10:26Z"
content_type: "source-note"
tags: ["ai-coding","agent-memory"]
verification_status: "primary-source-checked"
---

# Effective harnesses for long-running agents

**原始依据**：[原文](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents)。本文为中文摘要；未保存全文。

**作者／规范的主张**：作者区分初始化会话和增量实现会话。前者建立启动入口、进度记录和版本基线，后者围绕可验收的小步工作留下工件。作者在自家设置中观察到单靠压缩不足以可靠完成长期开发任务。

**证据边界**：这是所报告的样例与工具组合，并非对任意代码库或模型的保证。

**关联**：「长任务不靠聊天历史续接」 · 「主题地图」
