---
title: Redesigning source control at Anthropic
source: Anthropic
original_url: https://www.anthropic.com/research/redesigning-source-control
source_urls:
- https://www.anthropic.com/research/redesigning-source-control
author: Anthropic
published_at: '2026-10-13'
collected_at: '2026-12-11T03:23:44Z'
updated_at: '2026-12-14'
content_type: source-note
tags:
- ai-research
- backfill
verification_status: primary-source-checked
public_reproduction: link-only
---

# Redesigning source control at Anthropic

## 英文原稿与中文译文

- 英文原稿：[官方来源](https://www.anthropic.com/research/redesigning-source-control)。
- 中文全文译文：未核实到允许在本公开库转载全文及公开完整译文的授权，因此不收录。下文是独立中文解读，不是逐段翻译。

## 中文解读

Scion 针对大量并发 checkout 的基础设施问题。要借鉴的是让工作节点只取必要的版本控制数据或文件，不是默认用新 VCS 替换 Git。

- 服务端提供 changeset、差异、合并基点及文件对象查询；只读分析可不铺完整工作树。
- 稀疏 checkout 先选择目录；虚拟化 checkout 则在读取文件时按需物化，二者解决不同层的浪费。
- 数据组件分开扩展，不依赖服务端保留一份完整物化仓库；这比让每个 worker 都做镜像更适于该公司的负载。
- 给派生索引与文件内容明确一致性和监控要求；访问更快不能证明基线或 diff 正确。
- 文中披露 CI／研究 checkout 和 CPU 的改善，应理解为其旧镜像方案与实际流量下的对照，而非通用收益率。

## 接入示例（自拟）

先让 3 个评审 Worker 通过现有 Git 托管 API 读相同 SHA 的 diff，只有运行集成测试的 Worker 申请 checkout；比较带宽和启动时延，并核对工件里的 SHA。

## 证据及适用边界

这是 Anthropic 内部工程案例，不意味着 Scion 可直接部署，也不证明在小仓库中额外做虚拟文件层划算。

「2026-12-11 两月回溯日志」 · 「主题地图」
