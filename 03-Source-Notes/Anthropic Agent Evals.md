---
title: "Demystifying evals for AI agents"
source: "Anthropic"
original_url: "https://www.anthropic.com/research/demystifying-evals-for-ai-agents"
author: "Anthropic"
published_at: "2026-01-09"
collected_at: "2026-12-11T03:10:26Z"
updated_at: '2026-12-14'
content_type: "source-note"
tags: ["agents","evals"]
verification_status: "primary-source-checked"
public_reproduction: link-only
---

# Demystifying evals for AI agents

## 英文原稿与中文译文

- 英文原稿：[官方来源](https://www.anthropic.com/research/demystifying-evals-for-ai-agents)。
- 中文全文译文：未核实到允许在本公开库转载全文及公开完整译文的授权，因此不收录。下文是独立中文解读，不是逐段翻译。

## 中文解读

Agent 会改变工具或环境状态；评测若只看最后一句话，就无法区别“答得像做完了”和“工作确实完成”。从生成可复核状态的任务开始更稳妥。

- 把任务、单次试验、执行轨迹、评分器和运行系统分开记录；模型与工具配置一起锁定。
- 优先使用文件、数据库或浏览器终态做确定性断言，不把 Agent 自报结果当验收工件。
- 适合机器验的先用程序评分；难量化的质量维度再配模型量表和人工抽查，明确评分依据。
- 多次试验区分 pass@k（至少一次过）与 pass^k（全部过）；前者适合候选搜索，后者看稳定性。
- 把未曾具备的能力测试与已具备能力的回归分开；离谱低分先读轨迹，查环境限制、评分器和题目歧义。

## 接入示例（自拟）

在临时库给录入助手一组含重复键和非法值的合成记录，从干净状态运行三次，同时断言合法落库、非法不写、报错能对应到行号；另存每次的输入版本和数据库快照。

## 证据及适用边界

通过测试不能推出线上可靠性；隔离测试、真实环境演练和人工验收分别提供不同证据。

关联：**：「先验收结果，再扩张自主性」 · 「主题地图」
