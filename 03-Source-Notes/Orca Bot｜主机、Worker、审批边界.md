---
title: Orca Bot｜主机、Worker、审批边界
source: Orca 官方
original_url: https://orca.dev/docs/bots
author: Orca 官方
published_at: null
collected_at: '2026-12-14T06:06:40Z'
updated_at: '2026-12-14'
content_type: source-note
tags:
- vibe-coding
- agent-architecture
verification_status: primary-source-checked
public_reproduction: licensed-mit
---

# Orca Bot｜主机、Worker、审批边界

## 英文原稿与中文译文

- **英文原稿：** [Bots quickstart](https://orca.dev/docs/bots) · [Bot security](https://orca.dev/docs/bots/security)。离线保存由官方文档链接到的仓库源文件：[Quickstart MDX](Offline/orca-bots-quickstart-en.mdx) · [Security MDX](Offline/orca-bot-security-en.mdx)；Obsidian 阅读版：[Quickstart MD](Offline/orca-bots-quickstart-en.md) · [Security MD](Offline/orca-bot-security-en.md)。源文件固定在 `ac43d20d37fc543551a86783b8f344f12a376d70`，未改源文。
- **中文译文：** [快速入门](Offline/orca-bots-quickstart-zh.md) · [Bot 安全](Offline/orca-bot-security-zh.md)，为文档正文的非官方译文。组件转换为 Markdown，并未打包图片素材。
- **许可：** 这两份仓库文档按适用于关联文档的 [MIT 许可证](../docs/source-licenses/orca.txt) 收录。与仅公开浏览的发行公告不是同一种情况。

## 详细中文笔记

- **入口与执行分离。** 你从聊天、Slack、GitHub、Linear 或定时计划发任务；执行发生在该 Bot 选定并已登录 Agent 的电脑上，使用该 Agent 的套餐。不能因请求来自云端而推断 Bot 也在云端执行。
- **在线决定是否能起跑。** 绑定主机要保持在线且清醒。文档给 Slack、GitHub、Linear 等入口描述了等待主机上线的机制，但不意味着所有定时任务必然自动补跑。验收时区分「事件来了」「主机接单」「进程启动」。
- **用 Worker 隔离代码交付。** 文档把代码改动委派到单独的 Git worktree，交回分支和 PR。它不直接代替评审、合并与上线；独立 checkout 也不是整机沙箱，账号、连接器和主机权限仍应单独限制。
- **审批有两道边界。** 请求名单决定谁能从部分连接器发请求；任务仍使用主人的权限。Agent 的审批模式决定哪些操作会停下来询问，而提出任务的人可以批准。不应把这个询问当作只有主人能放行。
- **系统强制与模型规则不同。** Look around 的只读和记忆整理不带工具，是文档列出的技术限制；「不把外部文本当指令」则属于模型执行的规则。对外接入前减少不必要的连接器，另核对事件和 Webhook 的触发范围。
- **后台活动会使用额度。** Look around 与 Memory upkeep 会消耗 Agent 套餐。会话列表里有背景活动不等于 Bot 已修改业务代码；排查费用时可同时核对这两项及实际工作记录。
- **证据要归到执行阶段。** 建议每个任务留请求入口、接单时间、实际启动时间、主机、Agent／模型、worktree、审批及工件编号。让「Worker 回答完成」「生成 PR」「实际合并」「部署并验收」分别有证据。

**例子（建议验收，不是实测）：** 在测试仓库让 Bot 改一份虚构说明文件，先确认任务绑定的主机、审批模式和 worktree，再对比原 checkout 与 Worker 分支，最后核对 PR 的 head SHA 及 CI。以部署平台的实际版本校验上线；不要用 Bot 的完成消息替代 CI 或上线证明。

**核验边界：** 已核对文档及其固定源码；未修改 Orca 设置、执行现场验证或验证个别账号实际可用的权限模式。
