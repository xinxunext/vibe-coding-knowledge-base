---
title: Orca｜远端终端重连不等于进程存活
source: Orca 官方
source_id: W04
original_url: https://github.com/stablyai/orca/releases/tag/v1.4.173
author: Orca 官方
published_at: '2026-08-05'
collected_at: '2026-12-14T06:22:38Z'
updated_at: '2026-12-14'
content_type: source-note
tags:
- history-backfill
- agent-architecture
verification_status: release-primary
public_reproduction: link-and-original-summary
---

# Orca｜远端终端重连不等于进程存活

## 英文原稿与中文译文

- **英文原稿：** [发布者原文](https://github.com/stablyai/orca/releases/tag/v1.4.173)。
- **中文译文：** 未核实 GitHub Release 说明文字有单独再发布授权；不把源代码许可证自动套给发布页文字。 本库提供原创中文要点，不收录全文或逐段译文。

## 详细中文笔记

- **连接、终端和进程是三层。** SSH 通道能恢复，不等于原终端已重新附着；窗口上显示了标签或历史预览，也不证明原进程还活着。
- **区分恢复用的旧数据与活性。** 该版本汇总了真实存活状态、恢复时填充标题与预览、订阅时附着未激活的远端守护会话等修复。标题能恢复只是其中一项。
- **区分控制通道问题与业务退出。** 官方修复包括 SSH 多路复用通道失效却仍显示连接、重连后界面卡住、标签和 Agent 状态跳动。断线提示本身不够用来判断构建是否失败。
- **按终端检查而非一键重跑。** 版本记录还涉及保留生成超时，以及可终止未能重新附着的远端 PTY；个别 PTY 投递被拒时尽量局部恢复，不牵连整个转发通道。
- **发布版本有坑。** v1.4.173 累积 v1.4.169 之后的系列改动。v1.4.172 因构建失败未发布，不能把它当成生产中可用的中间版本。

**例子（建议验收，不是实测）：** 在非生产 SSH worktree 启动一次只向临时目录写日志的测试作业，中断再接回客户端。记录主机与进程标识是否一致、SSH 是否可用、是否回到原终端、日志是否连续及最终退出码。先查原作业是否还写入，避免再启动第二份。

**核验边界：** 以上为发布说明与测试建议；未复现实例，也没有关于断电后进程可存续的结论。

关联：「半年回溯｜工程架构与自媒体」
