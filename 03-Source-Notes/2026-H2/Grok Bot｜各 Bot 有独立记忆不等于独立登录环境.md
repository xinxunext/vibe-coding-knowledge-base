---
title: Grok Bot｜各 Bot 有独立记忆不等于独立登录环境
source: Grok 官方
source_id: W06
original_url: https://docs.grok.com/grok-bot/how-grok-bot-works
author: Grok 官方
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

# Grok Bot｜各 Bot 有独立记忆不等于独立登录环境

## 英文原稿与中文译文

- 英文原稿：[Grok 官方 · How Grok Bot works](https://docs.grok.com/grok-bot/how-grok-bot-works)
- 中文译文：未核实到原页允许公开转载全文或发布完整译文的授权，因此不收录全文。下文是中文解读，不是逐段翻译。

## 中文要点

- **区分共享身份事实和岗位记忆。** 官方示例将姓名和时区作为多 Bot 共用信息，将具体偏好、岗位规则和带日期的工作日志留在对应 Bot。
- **能解释依据，不代表依据已更新。** 可以让 Bot 说出它用了哪条偏好或哪次工作记录；遇到已变更的报销规则、平台账号或收件地址，应以现有正式记录为准。
- **屏幕不等于隔离边界。** 每个 Bot 可以有自己的操作屏幕，但官方描述的是共享云电脑；一个 Bot 在站点登录，其他 Bot 也会处于已登录状态。
- **登录是另一条路径。** 官方示例通过 Vault、获准的 1Password 登录或安全表单处理凭据；不要为了让 Bot 记住账号而把密码写进记忆或项目文件。
- **按权限而非名字划分职责。** 研究、起草和发布可以分岗位；但真正的访问隔离要分别确认计算环境、登录主体和连接器权限，不能靠给 Bot 换名字。

## 应用示例

让研究 Bot 用公开材料，草稿 Bot 仅写内部工作区，发布人通过独立授权环境处理最终发布。验收先用无敏感数据的账号检查研究角色是否能打开发布入口、是否出现现有登录；若能，岗位分工仍有效，但不能当作安全隔离。未操作真实账号。

**核验边界：** 当前可核官方文档，不推断最初发布日期，不计为已发表的半年历史条目。

关联：「半年回溯｜工程架构与自媒体」
