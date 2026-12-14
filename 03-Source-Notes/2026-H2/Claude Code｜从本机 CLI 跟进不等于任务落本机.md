---
title: Claude Code｜从本机 CLI 跟进不等于任务落本机
source: Anthropic Claude 官方
source_id: W07
original_url: https://code.claude.com/docs/en/claude-code-on-the-web
author: Anthropic Claude 官方
published_at: null
collected_at: '2026-12-14T06:22:38Z'
updated_at: '2026-12-14'
content_type: source-note
tags:
- history-backfill
- agent-architecture
verification_status: current-doc
public_reproduction: link-only
---

# Claude Code｜从本机 CLI 跟进不等于任务落本机

## 英文原稿与中文译文

- 英文原稿：[官方来源](https://code.claude.com/docs/en/claude-code-on-the-web)。
- 中文全文译文：未核实到允许在本公开库转载全文及公开完整译文的授权，因此不收录。下文是独立中文解读，不是逐段翻译。

## 中文解读

终端既可能发送消息到云端，也可能实际运行本地会话。先用会话 ID 和工件位置查执行地点，避免被打字入口误导。

- 启动云任务与追发给已有会话是两类操作；后者需要指定云会话，而非重新运行原任务。
- 追发可从已登录的另一台机器做。它使用账户凭证，不上传该机器的本地会话状态。
- 命令入队后即可退出，无需等云 Agent 回复；提交成功不等于已处理或运行完成。
- 若要继续在本地终端执行，应查看当前官方文档的 teleport 工作流和要求；本地 resume 与云会话不是一个来源。
- 目录、凭证、依赖和可用权限应以实际运行环境为准，而不是以消息发送端为准。

## 接入示例（自拟）

主电脑关闭前提交云端测试；另一台电脑发消息要求再跑一个合成用例，等云回执指明环境、SHA 和结果位置。若想改成本机跑，单独核对本地 checkout 和会话继续方式。

## 证据及适用边界

当前文档核对，不推断首发日期；本例未登录或迁移任何真实会话，不将功能说明视为权限或计划已开通。

关联：「半年回溯｜工程架构与自媒体」
