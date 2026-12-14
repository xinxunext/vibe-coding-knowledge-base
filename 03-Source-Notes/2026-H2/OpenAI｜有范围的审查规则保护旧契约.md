---
title: OpenAI｜有范围的审查规则保护旧契约
source: OpenAI 官方
source_id: W05
original_url: https://developers.openai.com/blog/custom-code-review-rules-for-codex
author: OpenAI 官方
published_at: '2026-07-20'
collected_at: '2026-12-14T06:22:38Z'
updated_at: '2026-12-14'
content_type: source-note
tags:
- history-backfill
- agent-architecture
verification_status: dated-primary
public_reproduction: link-only
official_translation_url: https://developers.openai.com/zh-Hans/blog/custom-code-review-rules-for-codex
---

# OpenAI｜有范围的审查规则保护旧契约

## 英文原稿与中文译文

- **英文原稿：** [Custom Code Review rules for Codex](https://developers.openai.com/blog/custom-code-review-rules-for-codex)（Hari Srikanth）。
- **中文译文：** [OpenAI 官方简体中文版](https://developers.openai.com/zh-Hans/blog/custom-code-review-rules-for-codex)。本页不转载英文或中文全文；以下为原创中文解读。

## 中文解读

先把人类反复审核的隐性旧契约变成可定位、可解释的审查规则，不要给所有 PR 再加一份笼统守则。

- 挑容易漏且后果明确的约束，如事件名被旧消费者订阅，不能直接改名。能用测试断言的部分依然写测试。
- 规则落在管理那段代码的路径。只有真正全仓共同遵守的要求放根目录，避免所有评审都看到大量无关前提。
- 写清安全替代路径。例如保留旧事件，再新增兼容字段；评审要指出哪个消费者、哪处变更和哪条规则。
- 设计反例和干扰样本：一个真违规，一个兼容改法，再放进有其他文件变化的 PR，看评审是否还能区分。
- 规则也要有维护责任。定期看误报、遗漏、普通缺陷覆盖和反馈可行动性，规则引发噪声就缩小范围。

## 落地例子

支付模块有移动 App 老版本依赖既有字段 `status`。试两支 PR：直接改为 `state` 应指出兼容风险；并存字段且旧断言仍通过则不应报错。

## 核验边界

官方评估是定制用例集的结果；不外推为在任意仓库上的准确率。以上是拟议验收，未独立运行。

关联：「半年回溯｜工程架构与自媒体」
