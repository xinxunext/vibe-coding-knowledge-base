---
title: Gemini Compute｜把有权限的控制面留在执行沙盒外
source: Google Gemini 官方
source_id: W08
original_url: https://cloud.google.com/blog/topics/ai-infrastructure/agent-compute-engine-deep-dive
author: Google Gemini 官方
published_at: '2026-10-22'
collected_at: '2026-12-14T06:22:38Z'
updated_at: '2026-12-14'
content_type: source-note
tags:
- history-backfill
- agent-architecture
verification_status: dated-primary
public_reproduction: link-and-original-notes-only
---

# Gemini Compute｜把有权限的控制面留在执行沙盒外

## 英文原稿与中文译文

- 英文原稿：[Inside Agent Compute Engine: Building the compute foundation for the agentic era](https://cloud.google.com/blog/topics/ai-infrastructure/agent-compute-engine-deep-dive)。
- 公开版不收录英文全文或中文全文译文。未在原文页面确认允许公开全文转载及翻译的授权。下文是中文原创解读。

## 中文解读

Google 的实现把决定下一步、控制身份的部分和运行模型建议命令的部分隔开。运行环境可以很完整，但不应因此带着整套生产凭证。

## 详细笔记

- **两个职责分开。** Harness 调用模型、组织任务并下发明确指令；独立 microVM 执行并返回输出。调用模型的权限不应自动传给运行代码的环境。
- **凭证不随工作文件复制。** Google 描述长期凭证不进入访客环境；目标后端请求由外部网关按会话身份和策略处理。短期会话身份不等于后端账户权限。
- **网络与文件各自验收。** 文件隔离无法替代出口控制，反过来也一样。即使看不到密钥，也要限制任务能读什么、能发送什么、发送到哪里。
- **审计记录连起来。** 用同一追踪 ID 关联批准、控制面工具调用、执行回执和出口判定，以区分模型建议与真正产生的动作。
- **跨轮恢复要测试。** 文章讨论空闲检查点与快速恢复。对真实项目应分别测恢复后的文件版本、会话隔离、延迟及成本，而不是看到快照就认为永久在线。

## 应用例子（合成）

在无真实凭证的测试环境试跑一个需要读合成 CSV 的任务；确认只挂载输入目录，访问相邻会话文件不可用，批准导出只含允许字段，并有可关联的拒绝/放行记录。

## 核验边界

已阅读官方原文。未测该服务、云环境配置或隔离保证；文章是 Google 对自有架构的描述，不适用于所有容器或 VM。

关联：「半年回溯｜工程架构与自媒体」
