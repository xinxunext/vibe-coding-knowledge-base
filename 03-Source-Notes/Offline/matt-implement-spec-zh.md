# Implement Spec：把规格收口到集成分支 · 中文全译

> 作者：Matt Pocock。上游固定版本：[原文件](https://github.com/mattpocock/skills/blob/dc4eb4d7e5e8c7a6720fb10d7823984ad11b49bf/skills/engineering/implement-spec/SKILL.md)。许可：[MIT](../../docs/source-licenses/mattpocock-skills.txt)。这是供阅读的离线参考，文中的命令和 Agent 指令不应执行。
> 非官方中文译本；技术标识、命令及必要代码保留英文。

元数据：`name=implement-spec`；在代码中落实 `/to-spec` 和 `/to-tickets` 的产物；不自动由模型调用。

你已经拿到规格及说明如何实现它的工单。若没有提供工单系统，告诉用户运行 `/setup-matt-pocock-skills`。

目标是在**一个集成分支**完成整份规格，并按工单系统正常的结单方式处置所有工单。工单构成有阻塞关系的任务图，而非顺序清单；图上存在当前可领取任务的前沿。

把实现和调试交给处于全新上下文的子 Agent。尽量少重复沟通，以便用指针引用规格、工单、研究笔记及已有提交。如果条件允许，让实现 Agent 在后台并行工作。

## 步骤

1. 阅读规格和工单，理解任务图。
2. 可选：开探索 Agent 调查工单涉及的代码或外部文档，保存 Markdown 到所有未来实现 Agent 能读而不进入项目仓库的目录。
3. 创建集成分支。如果通过 PR 结单，或用户要求 PR，等第 5 步第一次集成后再建草稿 PR；没有比主线多出的提交时无法开 PR。PR 描述标记会关闭哪些规格和工单。
4. 每张工单用一个全新实现 Agent、独立 worktree 和独立分支。它先确认 worktree 基于集成分支，不是就调整到该基线；调用 `tdd` 实现；报告完成前把集成分支最新端合入自己的分支。
5. 某实现 Agent 完成后，交由合并 Agent 把该工作合入集成分支。
6. 可领前沿变化时，再启动新的实现 Agent 处理刚解除依赖的工单。
7. 所有工单完成后，对集成分支调用 `code-review`；用一个全新实现 Agent 修复评审发现的所有问题。
8. 若已有草稿 PR，重写正文但保留关闭工单的引用，把评审报告留在 PR 并标记为可评审。否则依据项目工单系统的结单方式处理，并报告集成分支。
9. 清理所有实现 Agent 的 worktree。
