---
title: Claude Code Code Mode
source: Anthropic
original_url: https://claude.com/changelog/claude-code-code-mode
source_urls:
- https://claude.com/changelog/claude-code-code-mode
author: Anthropic
published_at: '2026-11-12'
collected_at: '2026-12-11T03:23:44Z'
updated_at: '2026-12-14'
content_type: source-note
tags:
- ai-research
- backfill
verification_status: primary-source-checked
public_reproduction: link-only
---

# Claude Code Code Mode

## 英文原稿与中文译文

- 英文原稿：[官方来源](https://claude.com/changelog/claude-code-code-mode)。
- 中文全文译文：未核实到允许在本公开库转载全文及公开完整译文的授权，因此不收录。下文是独立中文解读，不是逐段翻译。

## 中文解读

这是工具调用形态的变化：先由 Claude 写一段 JavaScript 串联调用，再把精简结果送回模型。不等于更换 MCP，也不是给工具额外授权。

- 常规流程每次调用后由模型读返回再决定；此模式可先在代码里把一条结果接到下一次调用。
- MCP 工具也可参与批处理；筛选和聚合后的返回不必包含全部明细。
- 缩短送回上下文的数据并不表示工具没有读过原数据；数据访问范围依旧需要最小化。
- 工具调用仍可见，公告给出 Ctrl+O 查看代码的方法；审计需要查实际调用，不只看最终摘要。
- 11 月公告列为实验性且默认关闭；12 月 10 日另补部分云厂商支持，CLI 版本等限制以官方要求为准。

## 接入示例（自拟）

用测试项目的 MCP 分页读取 200 条合成工单，按状态汇总，同时返回三条脱敏异常样本；对照普通模式测回传 token、实际调用次数及是否漏算。

## 证据及适用边界

公告证明功能存在，不证明特定安装能启用，不预设 token 或总耗时节省，也不能用“模型只看到汇总”代替访问审计。

「2026-12-11 两月回溯日志」 · 「主题地图」
