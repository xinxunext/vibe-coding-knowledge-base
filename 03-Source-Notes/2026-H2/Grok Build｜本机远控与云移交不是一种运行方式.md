---
title: Grok Build｜本机远控与云移交不是一种运行方式
source: Grok 官方
source_id: W06
original_url: https://docs.grok.com/build/whats-new
author: Grok 官方
published_at: null
collected_at: '2026-12-14T06:22:38Z'
updated_at: '2026-12-14'
content_type: source-note
tags:
- history-backfill
- agent-architecture
verification_status: current-doc-with-date-marker
public_reproduction: link-only
---

# Grok Build｜本机远控与云移交不是一种运行方式

## 英文原稿与中文译文

- 英文原稿：[Grok 官方 · The new Grok Build CLI](https://docs.grok.com/build/whats-new)
- 中文译文：未核实到原页允许公开转载全文或发布完整译文的授权，因此不收录全文。下文是中文解读，不是逐段翻译。

## 中文要点

- **统一 CLI 不等于统一执行地点。** 新的 CLI 同时提供远控与云移交，但两个入口解决的是观察/引导和继续运行两件不同的事。
- **Remote Control 仍吃本机环境。** 在另一个设备看会话或引导任务，命令、文件修改和测试仍由发起端完成。官方流程使用 `/remote` 并需批准配对设备。
- **Cloud send 切换到云 Agent。** 会话中可用 `&` 移交；shell 的 `grok cloud send -m "<task>"` 用新提示启动云任务。不要把后者当作同一个本地进程被搬走。
- **移交前看 Git 改动。** 该文档说明两种 Cloud send 入口都要求 Git 仓库具备 `origin`，并提示会以新分支推送本地改动，包括未推送提交与未提交文件；授权远控不是授权将这些文件推到远端。
- **可复现是新的验收项。** 建议记录实际执行端、提交或分支、环境工具链与测试输出；只存在于本机的证书、设备、路径和测试资源不能默认在云端可用。

## 应用示例

手机上看见 Mac 正在跑单测，只验收了远控；另起无敏感改动的测试仓，核对移交分支和云端测试回执，在关闭本地终端后查看结果，才是在验收云运行。两条路径均未实测。

**核验边界：** 当前可核官方文档，不推断最初发布日期，不计为已发表的半年历史条目。

关联：「半年回溯｜工程架构与自媒体」
