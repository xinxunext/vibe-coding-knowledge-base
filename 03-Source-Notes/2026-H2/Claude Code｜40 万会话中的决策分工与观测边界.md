---
title: Claude Code｜40 万会话中的决策分工与观测边界
source: Anthropic Claude 官方
source_id: W07
original_url: https://www.anthropic.com/research/claude-code-expertise
author: Anthropic Claude 官方
published_at: '2026-06-16'
collected_at: '2026-12-14T06:22:38Z'
updated_at: '2026-12-14'
content_type: source-note
tags:
- history-backfill
- agent-architecture
verification_status: dated-primary
public_reproduction: link-only
---

# Claude Code｜40 万会话中的决策分工与观测边界

## 英文原稿与中文译文

- 英文原稿：[官方来源](https://www.anthropic.com/research/claude-code-expertise)。
- 中文全文译文：未核实到允许在本公开库转载全文及公开完整译文的授权，因此不收录。下文是独立中文解读，不是逐段翻译。

## 中文解读

研究从会话记录观察人和模型各自做哪些决定。对工作流最实用的启发是让人先定义“做什么、算不算好”，然后独立检查模型如何实现及是否达到预期。

- 约 40 万个 2025 年 10 月至 2026 年 4 月会话构成隐私保护分析，并非随机分配工具的实验。
- 典型会话中人承担更多规划类选择，而 Claude 承担更多实现类选择；这是观察结果，不是强制组织规范。
- 作者区分根据对话判断成功和有硬证据支持的成功；相符提交或通过的测试记录能增强后者，但都看不到业务最终结果。
- 作者按会话表现估计领域专长，等级越高与成功率越高相关；新手到中等的差距大于中等到专家，并不能证明培训会带来同幅度增益。
- 没有明确目标的会话从某些成功度分析排除；不要把该分母和全量会话成功率混用。

## 接入示例（自拟）

需求方给导入任务定范围、风险和验收断言，Worker 决定事务实现。回执把“单测通过”“已合并”“已发布”“业务验收完成”列为不同状态。

## 证据及适用边界

这是历史使用样本和基于记录的分类，不推导现有能力、生产价值、跨产品表现或因果关系。

关联：「半年回溯｜工程架构与自媒体」
