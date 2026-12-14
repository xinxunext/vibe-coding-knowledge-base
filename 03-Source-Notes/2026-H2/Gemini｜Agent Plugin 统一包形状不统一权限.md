---
title: Gemini｜Agent Plugin 统一包形状不统一权限
source: Google Gemini 官方
source_id: W08
original_url: https://developers.googleblog.com/agent-plugins-package-your-skills-tools-and-more/
author: Google Gemini 官方
published_at: '2026-08-06'
collected_at: '2026-12-14T06:22:38Z'
updated_at: '2026-12-14'
content_type: source-note
tags:
- history-backfill
- agent-architecture
verification_status: dated-primary
public_reproduction: link-and-original-notes-only
---

# Gemini｜Agent Plugin 统一包形状不统一权限

## 英文原稿与中文译文

- 英文原稿：[Agent Plugins package your skills, tools, and more](https://developers.googleblog.com/agent-plugins-package-your-skills-tools-and-more/)。
- 公开版不收录英文全文或中文全文译文。Google 开发者文档的 [站点政策](https://developers.google.com/terms/site-policies) 要求查看具体页面的许可声明；未在这篇开发者博客确认许可。下文是中文原创解读。

## 中文解读

Agent Plugins 1.0 把多组件插件包装成可识别的目录。标准化的是不同客户端寻找组件的方式，不是允许它们执行动作的规则。

## 详细笔记

- **共享部分属于包格式。** `plugin.json` 负责标识，技能放在 `skills/`，MCP 声明放在 `mcp.json`，客户端不必猜组件路径或 MCP 传输类型。
- **宿主特性与可移植核心分开。** 专属扩展可以单列命名空间。若关键技能只能依赖某个客户端的 hook，就不应把整包标成同等可用。
- **权限不是清单字段的副作用。** 安装、分发、审批、沙盒和来源验证不由该规范兜底。两个客户端能读同一份包，不意味着都能或都该访问数据库。
- **组件失败要看得见。** 原文提到一个 MCP 服务器启动失败时其余技能仍可加载。设计应区分降级可用与当前任务不可完成，不能让查询失败后却产出数据周报。
- **不是所有材料都应打包。** 单技能或单一客户端的轻量工具可先独立维护。跨客户端复用一组技能与工具时，再承担插件发布和兼容测试成本。

## 应用例子（合成）

把「工单摘要技能 + 只读工单 MCP」装进一包，在两个宿主分别测试技能识别、未批准查询被拒、查询服务断开时明确提示；另测某宿主专属 hook 缺失不影响另一端。

## 核验边界

已阅读官方原文。来源说明规范及发布时的集成情况；未安装插件，未比较指定客户端实现。

关联：「半年回溯｜工程架构与自媒体」
