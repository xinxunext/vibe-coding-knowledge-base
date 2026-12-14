---
title: Grok Build｜Projects 的协调和执行不在同一角色
source: Grok 官方
source_id: W06
original_url: https://docs.grok.com/build/agents-window/agent/projects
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

# Grok Build｜Projects 的协调和执行不在同一角色

## 英文原稿与中文译文

- 英文原稿：[Grok 官方 · Projects](https://docs.grok.com/build/agents-window/agent/projects)
- 中文译文：未核实到原页允许公开转载全文或发布完整译文的授权，因此不收录全文。下文是中文解读，不是逐段翻译。

## 中文要点

- **协调者不亲自写代码。** 官方将计划、派单和结果回收给 coordinator，具体代码修改交给执行 Agent；用户可以单独打开执行 Agent 查看或与它沟通。
- **共享项目文件减少反复交接。** 官方描述项目可在它使用的本地和云机器同步一组上下文文件，以保留调查、测试线索和产物，但同步不等于它们永远是最新版本。
- **跨仓移动需要授权。** 当任务需要其他仓或环境时，协调者按官方流程请求访问并在那里启动执行 Agent；一个项目能看见线索不等于能写相邻仓。
- **本地验证不能被云结果替代。** 官方描述项目可派本地 Agent 处理需要本机的工作。建议每条验证记录主机、分支或提交、运行命令及证据，必要时标出仍需物理验收。
- **项目的启动位置与执行地点应分开写。** 文档说项目运行在 Cloud Agents 上，并有计划与隐私模式限制；团队管理场景应先核实开通条件和代码处理要求。

## 应用示例

协调者登记“浏览器测试由云端执行；扫码焦距和打印由本机验证，分别回传证据”。若只收到云端测试，协调者可以交付代码检查结果但不能标记物理验收完成。项目和权限未实测。

**核验边界：** 当前可核官方文档，不推断最初发布日期，不计为已发表的半年历史条目。

关联：「半年回溯｜工程架构与自媒体」
