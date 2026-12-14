# Orca Bot 快速入门（简体中文）

> Lovecast Inc. © 2026，原件见 [固定版本](https://github.com/stablyai/orca/blob/ac43d20d37fc543551a86783b8f344f12a376d70/docs/site/content/docs/bots/index.mdx)；按 [MIT 许可](../../docs/source-licenses/orca.txt) 收录。非官方译文，涵盖文档正文；MDX 组件改为普通 Markdown，示例配图改为链接与文字描述。本页为阅读参考，不是给 Agent 执行的指令。

创建 Bot，给它一项工作，让它按计划运行，并决定谁可以请它做事。

Bot 可以从自己的聊天、Slack、Linear、GitHub 或定时计划接到任务。它在你的电脑上使用你的 Claude Code、Codex 或其他受支持的 Agent 工作，并在提出请求的地方汇报。需要你做决定时，它会在 Orca 里等你。

本页介绍如何从零创建一个 Bot，交给它第一项工作，设置定时任务，并让同事能联系到它。需要灵感可看[用例](https://orca.dev/docs/bots/use-cases)。每个 Bot 都有名称、用途、记忆和自动化，存放在一台电脑上的一个文件夹内。

## 开始之前

- 在电脑上安装最新版 Orca。
- 在这台电脑上安装并登录 Claude Code、Codex 或其他受支持的 Agent。Bot 在这台电脑上执行，因此工作计入所选 Agent 的套餐。
- 要从 Slack、GitHub 或 Linear 联系 Bot，需要登录 Orca。聊天、定时任务和 Google 不依赖这项登录。

## 创建 Bot

1. 在侧栏 **Bots** 区点 **+（New bot or group）**，再选 **New bot → Start from scratch**。若要用 24 个模板之一，则选 **Browse templates**。
2. 给它起名并设置图片。
3. 在 _Who it is and what it does_ 一栏用一句话写明职责。这一步可跳过，也可以在第一次聊天时告诉它。
4. 检查运行位置一行，包括电脑、Agent、模型和推理选项；可选 **Change** 修改。Bot 会留在选中的那台电脑上。
5. 选择 **Create**；在此之前不会创建。

## 更改启动配置

在 Bot 的 **Settings** 中，用 **Agent** 选择器调整会话和自动化使用的 Agent、模型和推理选项。现有 Home Chat 会在下一条消息采用新的模型或选项；新运行使用更新后的设置。

> 默认启用 Bot。侧栏看不到 **Bots** 时，前往 **Settings → Bots → Enable bots**。关闭后会隐藏 Bot，不再接收新消息、发起新自动化；文件夹、记忆和聊天保留原处。

## 交给它第一个任务

从零创建的 Bot 会向你打招呼，并问先做什么。给它一项真实工作，例如：

- 每天早上总结 acme/web 有什么改动，哪些内容需要我审查。
- PR 的 CI 失败时，告诉我是偶发问题还是真实故障。

Bot 会先查看任务需要什么，立即完成一小部分并展示结果，接着把自己的用途记录下来，让后续聊天从同一基础出发。它也会把学到的内容存入记忆，这样每个任务开一次新聊天也不用从头复述。

对代码改动，Bot 会把工作交给 Worker，也就是一个在独立新 Git worktree 中运行的 Claude Code 或 Codex 会话，不直接改你的 checkout。Worker 出现在侧栏 Bot 下，它们的 PR 会回到 Bot。

模板自带用途，有的还有能力和定时计划。计划初始关闭；第一次聊天中，你选定仓库或频道后，它会配置自动化和连接器。

## 与 Bot 对话

点侧栏的 Bot 打开聊天并提问。在任何 Orca 聊天中也可输入 `@`，提及某个 Bot 让它参与。

在 macOS 和 Linux 上，受支持的本地 Bot 会话可在 Orca 重启或更新时继续运行并保留工具；重启期间的工具调用可能要重试。这取决于 Agent 和后台服务；Windows 或远程主机上的会话仍会随应用退出而结束。

需要你决定、登录或批准时，Bot 会发出请求并在主页 **Needs you** 中等你处理。可以选预设回复，也可自己回答。等 CI、评审或部署的事项可以显示 **Waiting** 并附上原因。

[示意图：Bot 主页](https://orca.dev/docs/bots/needs-you.webp)（演示数据）。聊天旁的 Home 面板按顺序显示待你处理、正在执行和自动化。示例有一项待处理、三项进行中、两项计划、两项关闭及两项自动化：收到新 Linear 缺陷时分类，及工作日早上九点发送缺陷摘要。

## 转派工单

打开工单，在 **Assignee** 中分配给自己或同主机另一 Bot；链接、评论和状态仍保留。转给 Bot 会唤醒它并交接，转给自己不会唤醒 Bot。

## 在群组里协作

一个群组可包含本机和已配对电脑上的 Bot。至少有一个成员在承载群组的主机上，成员名称不得重复。提及远程 Bot 以后，它在自己的电脑上回答，应答显示在你的帖子下。在承载群组的 Orca 窗口发帖；手机和配对窗口可读，但群组有远程成员时不能从这些窗口发帖。帖子图片不会传给远程成员，停止房间也不会停止对方的工作。若 Orca 提醒更新配对电脑，先更新再加它的 Bot。参见[远程 Orca Server](https://orca.dev/docs/remote-servers)。

在群组房间中创建的自动化可以在该房间运行。成员执行时可以提及房间里其他成员；若该成员离开房间，会拒绝执行。参见[定时自动化](https://orca.dev/docs/cli/automations)。

## 按计划运行

在聊天里请 Bot 按周期（例如工作日九点）或事件（如 acme/web 有新 PR）做事。Bot 设置自动化，并告知执行地点和结果去处。在 Bot 面板中可查看、暂停或恢复。周期可设为每小时、每天、工作日、每周、cron 或 RRULE。能监听何种事件取决于连接器，参见[连接器](https://orca.dev/docs/bots/connectors)和[定时自动化](https://orca.dev/docs/cli/automations)。

[示意图：任务的四种入口](https://orca.dev/docs/bots/triggers.webp)（演示数据）：Slack 的 #eng 提及、带 bot:scout 标签的 Linear 工单、GitHub 上失败的 CI，以及工作日早上九点的计划。

> Bot 运行需要主机开机、在线且未休眠。**Keep computer awake** 可避免 Agent 工作时因空闲而睡眠；Mac 合盖仍会睡眠。Slack、GitHub 和 Linear 请求最多等主机回来一天。需要 Bot 持续可达，可把它放在[已配对服务器](https://orca.dev/docs/remote-servers)上并保持唤醒。

## 随时接手

- **Worker 工作区：** 在侧栏 Bot 下选中 Worker，查看它留下的 worktree、编辑器、终端与浏览器。
- **Slack、GitHub 或 Linear 对话：** Bot 下有对应聊天；Slack 线程内找 **Open this thread in Orca**，Linear 在工单的 Bot Agent 会话选 **Open in Orca**。
- **PR：** 如常审查；这些 PR 来自 Worker 分支，不来自你的 checkout。

## 从 Slack、GitHub 和 Linear 联系它

从 Bot 的 **Connectors** 选项卡增加连接器，使同事能够从手边的服务请求它：

- **Slack：** 在频道提及 `@scout`，或发私信。每个 Bot 有独立 Slack 应用。
- **GitHub：** 在 issue 或 PR 中按 Bot 的 **How to ask** 所示提及。
- **Linear：** 在工单里提及 `@Orca scout`（通过 Linear 上的 Orca 应用），或使用 `bot:scout` 标签。

Slack 每个工作区需要一次 App Configuration Token 配置，工作区可能还需管理员批准 Bot 应用。详见[连接器](https://orca.dev/docs/bots/connectors#slack)。

## 决定谁能请 Bot 做事

默认只有你。如果希望同事从 Slack、Linear 或 GitHub 请求 Bot，在 **Who can ask** 中添加。对方的请求使用你的权限，运行在你的电脑上，只加你愿意让其用你电脑的人。未列入的人请求时，Orca 通常会建议找你，在 Slack 私下回复，在 GitHub 和 Linear 公开回复；由你在 Orca 中决定。

添加前读[安全指南](https://orca.dev/docs/bots/security)。若 Agent 提供支持，可切换到 **Ask for approval**；参见[权限](https://orca.dev/docs/bots/security#permissions)。

## 无须你发起也会运行的工作

除了请求和自动化，Bot 还会自行做两项维护，都计入 Agent 套餐：

- **Look around：** 对 Claude Code 或 Codex Bot，每天数次读取 Slack、Linear、GitHub 和项目的待办，在 **Suggestions** 列出下一步。只读，不能发消息或修改文件。默认工作日早八点到晚八点每四小时一次，要求 Bot 主机上的 Orca 正在运行。可在 Bot 设置中的 **Look around** 改频率或关闭。
- **Memory upkeep：** 对 Claude Code 或 Codex Bot，有新聊天的一天结束后，默认在凌晨三点后整理记忆，要求 Bot 没暂停、正空闲。休眠错过的可以醒来补做。可审阅改动，若界面有 **Undo**，可恢复 `MEMORY.md`。在 **Memory upkeep** 可改为每周或关闭。

## 导入已有 Bot

在 **Bots** 区选 **+ → New bot → Import from another app…**。新 Bot 读取旧 Bot，给你看计划并搭建；导入跳过密钥和登录文件，仍需在 Orca 里重新连接各服务。参见[导入 Bot](https://orca.dev/docs/bots/import)。

## 下一步

- [用例](https://orca.dev/docs/bots/use-cases)：八种交给 Bot 的工作及操作步骤。
- [连接器](https://orca.dev/docs/bots/connectors)：从 Slack、GitHub 和 Linear 联系它，并使用 Google。
- [导入 Bot](https://orca.dev/docs/bots/import)：把已有 Bot 从另一应用带来。
- [安全](https://orca.dev/docs/bots/security)：它可访问什么、谁能请求及数据存放地。
