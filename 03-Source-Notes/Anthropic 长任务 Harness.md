---
title: "Effective harnesses for long-running agents"
source: "Anthropic"
original_url: "https://www.anthropic.com/research/effective-harnesses-for-long-running-agents"
author: "Anthropic"
published_at: "2025-11-26"
collected_at: "2026-12-11T03:10:26Z"
updated_at: '2026-12-14'
content_type: "source-note"
tags: ["ai-coding","agent-memory"]
verification_status: "primary-source-checked"
public_reproduction: link-only
---

# Effective harnesses for long-running agents

## 英文原稿与中文译文

- 英文原稿：[官方来源](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents)。
- 中文全文译文：未核实到允许在本公开库转载全文及公开完整译文的授权，因此不收录。下文是独立中文解读，不是逐段翻译。

## 中文解读

文章处理的是超出单个会话的编码任务：新会话如何安全续作，而非如何让旧会话永远不关。关键是把进度放入下一会话能直接观察的仓库工件。

- 初始化步骤负责建立统一启动脚本、进度文件、Git 基线与端到端功能清单。
- 功能清单要能区分未实现与已验证；以可观察行为作完成标准，而不是列抽象模块。
- 新会话先读最近提交和交接，再跑最小冒烟；发现历史问题，不在错误基线上继续扩功能。
- 每个执行会话围绕一个可验收的功能切片，避免启动多个功能却没有可以接手的落点。
- 真正跑过相关行为测试才改清单状态；结束时提交并记下证据、限制和下一步。

## 接入示例（自拟）

先把 CSV 导入拆成“有效行入库”“重复键拒绝”“错误行可定位”。本轮只做重复键，用临时库导入两条同键记录，验证事务和错误回执后才标完成。

## 证据及适用边界

原文是特定模型和开发场景的工程案例；浏览器冒烟不能替代生产发布、真实设备验收或权限检查。

关联：**：「长任务不靠聊天历史续接」 · 「主题地图」
