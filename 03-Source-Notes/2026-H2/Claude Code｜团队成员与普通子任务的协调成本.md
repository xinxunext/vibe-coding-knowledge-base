---
title: Claude Code｜团队成员与普通子任务的协调成本
source: Anthropic Claude 官方
source_id: W07
original_url: https://code.claude.com/docs/en/agent-teams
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

# Claude Code｜团队成员与普通子任务的协调成本

## 英文原稿与中文译文

- 英文原稿：[官方来源](https://code.claude.com/docs/en/agent-teams)。
- 中文全文译文：未核实到允许在本公开库转载全文及公开完整译文的授权，因此不收录。下文是独立中文解读，不是逐段翻译。

## 中文解读

普通子任务把结果归还主会话；Agent Teams 用独立会话、共享任务清单和消息协调。是否值得增加协调层，应由任务依赖决定。

- 独立调查、只需要向主会话汇报时，优先普通子任务，不必引入横向通信。
- Teams 更适合成员需交换发现、观察任务依赖或共享进度的工作；独立上下文意味着每位成员都要拿到关键背景。
- 共享清单只表达协调状态，不能自动解决两个 Agent 修改同一文件的问题，先划定写入边界。
- 让成员先提交计划可以增加实现门槛，但 lead 的计划批准与用户授权不是一回事。
- 多会话并行会增加 token 与收尾成本；当前文档将其列为实验功能，启动、恢复和关闭有已知限制。

## 接入示例（自拟）

用三个只读角色检查同一 PR 的数据迁移、权限和回归，各报可定位的发现，最后由一个负责人归并；若只需收集日志，改普通子任务。

## 证据及适用边界

笔记只对应当前文档，不推断首发时间，不计回溯历史，也不声称已在某个 CLI 安装中验证。

关联：「半年回溯｜工程架构与自媒体」
