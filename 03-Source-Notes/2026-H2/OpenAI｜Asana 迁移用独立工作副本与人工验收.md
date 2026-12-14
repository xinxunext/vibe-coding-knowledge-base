---
title: OpenAI｜Asana 迁移用独立工作副本与人工验收
source: OpenAI 官方
source_id: W05
original_url: https://openai.com/index/asana/
author: OpenAI 官方
published_at: '2026-08-18'
collected_at: '2026-12-14T06:22:38Z'
updated_at: '2026-12-14'
content_type: source-note
tags:
- history-backfill
- agent-architecture
verification_status: dated-primary
public_reproduction: link-only
official_translation_url: https://openai.com/zh-Hans-CN/index/asana/
---

# OpenAI｜Asana 迁移用独立工作副本与人工验收

## 英文原稿与中文译文

- **英文原稿：** [Asana completed a years-long code migration in 2 weeks with Codex](https://openai.com/index/asana/)（OpenAI 客户案例）。
- **中文译文：** [OpenAI 官方简体中文版](https://openai.com/zh-Hans-CN/index/asana/)。本页不转载英文或中文全文；以下为原创中文解读。

## 中文解读

规模化迁移值得并行的是边界明确的重复改动；人工验收与集成结果仍要单独安排。

- 官方案例目标是移除 Enzyme，避免老测试系统阻碍前端升级。短提示和明确目标不等于没有迁移约束。
- 将独立任务给不同 Agent；案例称最多四个同时工作且各用一份代码副本。自行试点可以按包或互不交叠的依赖集拆片。
- 先固定行为基线。迁移断言逻辑不是改语法，不能以测试文件增加或旧依赖消失代替行为等价。
- 设置两道检查：单片改动由负责工程师看，合并后另跑跨包集成并排查共享测试工具。
- 把工程师复核时间、失败重跑与基础设施费用纳入成本记录。原文约 1.2 万美元指模型和基础设施，不是完整成本。

## 落地例子

在三个前端模块替换过时测试框架。先保存用户关键行为清单；每位执行者单独改一块；最终跑总套件并搜索旧依赖的动态加载。若共享 mock 需改动，另开集成任务。

## 核验边界

约两周是客户案例的报告结果，所谓原需多年是按老节奏推算，不是对照实验，也不能作为他处工期报价。

关联：「半年回溯｜工程架构与自媒体」
