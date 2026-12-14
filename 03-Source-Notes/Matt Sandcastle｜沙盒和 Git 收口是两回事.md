---
title: Matt Sandcastle｜沙盒和 Git 收口是两回事
source: Matt Pocock GitHub
original_url: https://github.com/mattpocock/sandcastle
author: Matt Pocock
published_at: null
collected_at: '2026-12-14T06:06:40Z'
updated_at: '2026-12-14T06:06:40Z'
content_type: source-note
tags:
- vibe-coding
- agent-architecture
verification_status: primary-source-checked
---

# Matt Sandcastle｜沙盒和 Git 收口是两回事

[上游库](https://github.com/mattpocock/sandcastle) 把 Agent、运行沙盒、任务追踪器和 Git 收口分开。README 描述 Docker/Podman 模板和当前分支、临时分支回并、指定分支等选择。沙盒隔离不等于分支保护和上线批准。

可迁移做法：先用测试仓和无真实密钥的环境，让 Worker 只交候选分支；回执记录 base/head、检查命令、实际结果和未跑项。维护者在最新基线上验证组合行为后，再决定是否合并。未运行 Sandcastle，不把当前 README 当视频所用版本。见 [[视频笔记｜Matt 的 AFK 软件工厂]]。
