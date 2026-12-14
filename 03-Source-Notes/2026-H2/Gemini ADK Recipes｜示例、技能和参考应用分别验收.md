---
title: Gemini ADK Recipes｜示例、技能和参考应用分别验收
source: Google Gemini 官方
source_id: W08
original_url: https://developers.googleblog.com/en/three-layers-one-repo-a-tour-of-googleadk-recipes/
author: Google Gemini 官方
published_at: '2026-10-15'
collected_at: '2026-12-14T06:22:38Z'
updated_at: '2026-12-14'
content_type: source-note
tags:
- history-backfill
- agent-architecture
verification_status: dated-primary
public_reproduction: link-and-original-notes-only
---

# Gemini ADK Recipes｜示例、技能和参考应用分别验收

## 英文原稿与中文译文

- 英文原稿：[Three layers, one repo: a tour of google/adk-recipes](https://developers.googleblog.com/en/three-layers-one-repo-a-tour-of-googleadk-recipes/)。
- 公开版不收录英文全文或中文全文译文。Google 开发者文档的 [站点政策](https://developers.google.com/terms/site-policies) 要求查看具体页面的许可声明；未在这篇开发者博客确认许可。下文是中文原创解读。

## 中文解读

同一仓库通过不同目录提供参考设计、可安装技能和可部署服务。共用来源不意味着三类交付用同一个验收结果。

## 详细笔记

- **`core/` 验证可复用模式。** Horizon 是长时运行参考样板。先复现最小会话，再分别验收会话状态、跨会话记忆、恢复、用户级隔离。
- **`plugins/` 关注可安装技能。** 零售示例需要理解助手加载说明、配置依赖及质量门禁。识别技能成功只是起点，换宿主时仍应验证权限和执行结果。
- **`contrib/` 关注全链路。** 参考服务要能跨进程启动、通过探针、收敛异常，并留可复查的部署与回收记录。进入仓库也不等于进了 Agent Garden 的精选目录。
- **机器读和人读各自可用。** 结构化清单便于代理发现，`AGENTS.md` 告诉代理怎么处理，人类还需要简洁 README 解释依赖、限制和验证路径。
- **已有 CI 不代表达标。** 文章列举可运行检查和行为评测；移植到自己的环境，需要重测网络权限、敏感数据边界、记忆行为和退出条件。

## 应用例子（合成）

为工单归档做三张验收卡：两轮重启后恢复同一编号；第二个宿主可读技能但未授权时不能抓数据；参考服务本地从冷启动到健康检查通过，能按步骤撤销部署。

## 核验边界

已阅读官方原文。未安装 Recipes、运行 Horizon 或创建云资源；GitHub 代码许可证不等于此博客或图片转载许可。

关联：「半年回溯｜工程架构与自媒体」

## 可离线阅读的官方配套文档

[Google ADK Horizon 的英文原稿、中文全译和中文要点](../Google%20ADK%20Horizon%EF%BD%9C%E4%BC%9A%E8%AF%9D%E3%80%81%E8%AE%B0%E5%BF%86%E5%92%8C%E6%89%A7%E8%A1%8C%E5%88%86%E5%B1%82.md) 已收录。它来自 Google 官方 Apache 2.0 仓库，是同主题的架构源码文档，不是本博客的译文。
