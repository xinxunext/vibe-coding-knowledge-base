---
title: OpenAI｜持久在线 Agent 把日志和敏感动作留在控制面
source: OpenAI 官方
source_id: W05
original_url: https://developers.openai.com/blog/securing-persistent-agents-like-openclaw-at-openai
author: OpenAI 官方
published_at: '2026-11-12'
collected_at: '2026-12-14T06:22:38Z'
updated_at: '2026-12-14'
content_type: source-note
tags:
- history-backfill
- agent-architecture
verification_status: dated-primary
public_reproduction: link-only
official_translation_url: https://developers.openai.com/zh-Hans/blog/securing-persistent-agents-like-openclaw-at-openai
---

# OpenAI｜持久在线 Agent 把日志和敏感动作留在控制面

## 英文原稿与中文译文

- **英文原稿：** [Securing persistent agents like OpenClaw at OpenAI](https://developers.openai.com/blog/securing-persistent-agents-like-openclaw-at-openai)（Kevin S Lin）。
- **中文译文：** [OpenAI 官方简体中文版](https://developers.openai.com/zh-Hans/blog/securing-persistent-agents-like-openclaw-at-openai)。本页不转载英文或中文全文；以下为原创中文解读。

## 中文解读

长期运行的 Agent 可以保留任务状态，但不应拥有管理自身权限、身份与审计记录的能力。

- 把网络、身份、沙箱配置等交给可信控制面，而不是交给 Agent 修改。Agent 生成的代码和运行目录应视为不可信输入。
- 按 Agent 和项目划分身份。只给实际需要的读、写权限，避免把人的全权凭据放入后台进程。
- 按用途限制工具和拿到的数据。查看状态与改变外部记录用不同权限；前者能自助，不意味着后者也可自助。
- 把敏感动作复核和关键日志放在 Agent 无法自行篡改的位置；日志记下主体、资源和结果，同时避免记录凭据或无关正文。
- 自动复核可作为额外判断层，但不能替代执行端强制限制。尤其应测试拒绝操作是否真的被工具端拒绝。

## 落地例子

让值班 Bot 用独立只读身份查看测试告警，并在重启后接续尚未处理的票据；另发起一条未批准的写操作作为负向验收，期待目标记录不变、审计保留拒绝事件。

## 核验边界

官方环境面向企业，权限实现不能直接等同于个人 Bot。这里不给生产配置模板，也未做部署或渗透测试。

关联：「半年回溯｜工程架构与自媒体」
