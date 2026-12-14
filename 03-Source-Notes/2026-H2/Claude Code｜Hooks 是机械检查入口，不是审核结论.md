---
title: Claude Code｜Hooks 是机械检查入口，不是审核结论
source: Anthropic Claude 官方
source_id: W07
original_url: https://code.claude.com/docs/en/hooks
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

# Claude Code｜Hooks 是机械检查入口，不是审核结论

## 英文原稿与中文译文

- 英文原稿：[官方来源](https://code.claude.com/docs/en/hooks)。
- 中文全文译文：未核实到允许在本公开库转载全文及公开完整译文的授权，因此不收录。下文是独立中文解读，不是逐段翻译。

## 中文解读

Hook 是在特定生命周期事件触发的既定检查，适合约束形状和时机。质量结论还要看目标行为是否通过验证。

- PreToolUse 在对应工具动作前，可用拒绝反馈挡住不合规动作；别把成功提示当作用户已批准。
- PostToolUse 是执行后的事件，适合记录结果或提醒下一步，不能回滚工具已发生的副作用。
- 匹配器限定工具或事件，避免每次调用都跑昂贵的验证；门禁必须覆盖所有预期写入路径。
- 不同事件接收的字段和阻断行为不同，不要把一个事件的规则或命令退出码语义照搬给另一个。
- 先测正常、拒绝、超时或 hook 自身异常的路径；结构完整与审查正确是两条独立门槛。

## 接入示例（自拟）

团队将修改范围限于临时 fixtures。前置检查拒绝越界目标；测试阶段再用两类输入验证业务语义，任务完成时用回执记录哪个 SHA 跑过哪些断言。

## 证据及适用边界

当前文档核对，不是历史发布日期，也没有在具体环境运行 Hook；不要把单个 hook 当独立权限沙箱。

关联：「半年回溯｜工程架构与自媒体」
