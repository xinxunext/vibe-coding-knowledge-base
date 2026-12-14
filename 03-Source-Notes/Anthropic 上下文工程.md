---
title: "Effective context engineering for AI agents"
source: "Anthropic"
original_url: "https://www.anthropic.com/research/effective-context-engineering-for-ai-agents"
author: "Anthropic"
published_at: "2025-09-29"
collected_at: "2026-12-11T03:10:26Z"
updated_at: '2026-12-14'
content_type: "source-note"
tags: ["context-engineering","agent-memory"]
verification_status: "primary-source-checked"
public_reproduction: link-only
---

# Effective context engineering for AI agents

## 英文原稿与中文译文

- 英文原稿：[官方来源](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents)。
- 中文全文译文：未核实到允许在本公开库转载全文及公开完整译文的授权，因此不收录。下文是独立中文解读，不是逐段翻译。

## 中文解读

把上下文当作运行时的有限工作区：它不只有提示词，还有检索结果、工具返回和历史。重点是给模型判下一步所需的证据，而不是尽量把资料塞满。

- 常驻短规则只写跨任务都有效的约束；把长篇业务说明放到可检索的版本化文件。
- 用路径、编号、保存的查询等轻量索引按需加载，读到目录后再收窄到段落。
- 工具返回直接给有判断价值的字段，避免原始长日志把当前目标挤出注意范围。
- 压缩会话能减轻历史负担，但交接不能只靠压缩；决策和待验证事项写入结构化工件。
- 子 Agent 适合隔离探索上下文，回主会话报结论、证据位置和未决疑点，不回整段轨迹。

## 接入示例（自拟）

处理 PR 验收时只预置仓库边界和验收要求；先凭 PR 编号取改动清单，再打开相关规格；把提交号、断言结果、阻塞项留给下一次执行。

## 证据及适用边界

不给出统一 token 阈值。这些设计仍要以本项目的检索命中率、误读次数及耗时对照验证。

关联：**：「长任务不靠聊天历史续接」 · 「主题地图」
