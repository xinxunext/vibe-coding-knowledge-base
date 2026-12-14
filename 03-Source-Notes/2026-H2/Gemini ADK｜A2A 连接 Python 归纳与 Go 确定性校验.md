---
title: Gemini ADK｜A2A 连接 Python 归纳与 Go 确定性校验
source: Google Gemini 官方
source_id: W08
original_url: https://developers.googleblog.com/build-cross-language-multi-agent-team-with-google-agent-development-kit-and-a2a/
author: Google Gemini 官方
published_at: '2026-06-22'
collected_at: '2026-12-14T06:22:38Z'
updated_at: '2026-12-14'
content_type: source-note
tags:
- history-backfill
- agent-architecture
verification_status: dated-primary
public_reproduction: link-and-original-notes-only
---

# Gemini ADK｜A2A 连接 Python 归纳与 Go 确定性校验

## 英文原稿与中文译文

- 英文原稿：[Build Cross-Language Multi-Agent Team with Google’s Agent Development Kit and A2A](https://developers.googleblog.com/build-cross-language-multi-agent-team-with-google-agent-development-kit-and-a2a/)。
- 公开版不收录英文全文或中文全文译文。Google 开发者文档的 [站点政策](https://developers.google.com/terms/site-policies) 要求查看具体页面的许可声明；未在这篇开发者博客确认许可。下文是中文原创解读。

## 中文解读

示例把合同处理拆为提取、校验、报告。Python/Gemini 擅长读文档，Go 校验器执行硬规则；A2A 连接现有服务，不迫使团队统一语言。

## 详细笔记

- **抽取不是决策。** 模型从模糊的条款中提出金额、日期、保险等候选字段，代码按明确政策判定。展示报告不应该修改校验结论。
- **接口与实现相互独立。** 示例用 Agent Card 发现 Go 服务，用 ADK 的 `RemoteA2aAgent` 接入。字段和错误语义仍需双方共同约定，协议只提供通信框架。
- **不确定状态必须可表达。** 缺失、格式无效、规则不通过和远程超时要分开。官方示范 Go 服务不可用时移交人工，不默认合同合规。
- **重试不等于再审批。** 用请求标识串联提取、规则版本和回执；重复请求应能识别。用固定输入单测校验器，另测服务不可用时的工作流。
- **别为拆分而拆分。** 跨团队、已有 Go 服务且独立审计有实际价值时，A2A 才值得；同进程函数能解决的小问题，不必引入网络边界。

## 应用例子（合成）

用合成采购单做三例：保额合法但低于测试政策阈值，应返回理由；币种识别不清，应标待审；Go 超时，应显示待人工而非生成通过报告。

## 核验边界

已阅读官方原文。没有运行示例或处理合同；接口细节以目标 A2A/ADK 版本为准，本笔记不作法律判断。

关联：「半年回溯｜工程架构与自媒体」
