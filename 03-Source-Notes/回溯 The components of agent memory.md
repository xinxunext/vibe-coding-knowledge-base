---
title: The components of agent memory
source: Anthropic
original_url: https://www.anthropic.com/research/components-of-agent-memory
source_urls:
- https://www.anthropic.com/research/components-of-agent-memory
author: Anthropic
published_at: '2026-11-06'
collected_at: '2026-12-11T03:23:44Z'
updated_at: '2026-12-14'
content_type: source-note
tags:
- ai-research
- backfill
verification_status: primary-source-checked
public_reproduction: link-only
---

# The components of agent memory

## 英文原稿与中文译文

- 英文原稿：[官方来源](https://www.anthropic.com/research/components-of-agent-memory)。
- 中文全文译文：未核实到允许在本公开库转载全文及公开完整译文的授权，因此不收录。下文是独立中文解读，不是逐段翻译。

## 中文解读

把轨迹、提炼后的知识、默认注入的记忆分层。离线整理可以跨会话校正和连线，但只有能回到原始证据、生命周期清楚的内容才适合提升层级。

- 保留可检索的底层记录让上层笔记可追查；不要只留下无法定位来源的总结。
- Wiki 适合连接跨文件事实；针对能用单一文件全文查到的内容，直接搜索有时更简单。
- 文章的内部问答中，成熟 Wiki 加搜索达到 61%，搜索单用为 53%，Wiki 单用最高 48%；这是特定题集的评分，不是上线收益。
- 默认注入的内容应少且稳定，错误笔记一旦被注入会跨会话重复出现；陈旧内容先降回索引。
- 并行整理要分配独占页面，防止共享表相互覆盖；二次整理可检查断链和遗漏，但必须能回到原记录。

## 接入示例（自拟）

为两端版本验收建每版本一页的索引，记录原始 PR 和上线回执；仅默认加载“先找台账再执行”的规则。针对“跨两产品查同一变更”和“单条 PR 查 SHA”分别测是否值得用 Wiki。

## 证据及适用边界

作者的评估不能证明定期整理总能提升表现；它也不是保存私有会话、客户材料或秘密的授权。

「2026-12-11 两月回溯日志」 · 「主题地图」
