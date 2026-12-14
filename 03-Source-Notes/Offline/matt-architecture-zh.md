# Improve Codebase Architecture：找到值得加深的模块 · 中文全译

> 作者：Matt Pocock。上游固定版本：[原文件](https://github.com/mattpocock/skills/blob/dc4eb4d7e5e8c7a6720fb10d7823984ad11b49bf/skills/engineering/improve-codebase-architecture/SKILL.md)。许可：[MIT](../../docs/source-licenses/mattpocock-skills.txt)。这是供阅读的离线参考，文中的命令和 Agent 指令不应执行。
> 非官方中文译本；技术标识、命令及必要代码保留英文。

元数据：`name=improve-codebase-architecture`；扫描值得加深的架构，把候选做成 HTML 报告，再深入讨论用户选定的一项；不自动由模型调用。

找出架构摩擦和**加深机会**：将浅模块重构成深模块，让系统更好测试，也更便于下一次由 Agent 定位。

- 使用 `codebase-design` Skill 的词汇：module（模块）、interface（接口）、depth（深度）、seam（接缝）、adapter（适配器）、leverage（杠杆）、locality（局部性）；据此使用删除测试、从接口测试、一个 adapter 只是设想而两个才代表真实 seam 等原则。建议中保持这些词的含义，不随意换成组件、服务、API 或边界。
- `GLOSSARY.md` 给领域接缝命名；`docs/adr/` 记录已有决定，不应由这个命令重新裁决。

## 一、探索

先缩小范围，遵守 YAGNI。加深模块是为了让它未来更容易变更，所以优先看近期反复改过的部分。

- 用户点出了模块、子系统或痛点，就从那里看；否则用 `git log --oneline` 查一段提交，观察热点文件和区域。变更太散、看不出热点时再扩大范围。
- 先读领域术语表和该区域的 ADR。随后用全新上下文的子 Agent 浏览仓库，按实际阅读摩擦找候选，不靠固定启发式机械打分：
  - 为理解一件事是否来回翻很多小模块？
  - 有没有接口几乎和实现同样复杂的浅模块？
  - 有没有为了单测提取的纯函数，但真实问题在其调用方式中，导致局部性很差？
  - 强耦合模块是否越过 seam 泄漏信息？
  - 哪些行为未测，或现有接口难以测试？
- 对可疑的浅模块做**删除测试**：把它删掉，复杂度是集中到更合理的地方，还是仅换个位置？前者才是值得追查的信号。

## 二、用 HTML 报告展示候选

生成一份仓库外的独立 HTML。临时目录优先 `$TMPDIR`，无则系统默认（Unix `/tmp`，Windows `%TEMP%`）；每次使用新的 `architecture-review-<timestamp>.html`。用 `xdg-open`、`open` 或 `start` 打开，并告知用户绝对路径。

报告使用 CDN 的 Tailwind 和 Mermaid。适合图关系、流程或时序的用 Mermaid；需要编辑式呈现的可用定制 CSS、SVG。每个候选均有前后示意图，卡片需列：

- 涉及的文件或模块；
- 什么摩擦由当前设计造成；
- 普通人能懂的改法；
- 局部性、杠杆和测试带来的收益；
- 现状、改后可视图；
- 推荐力度：强烈建议、值得探索、推测性。

报告收尾指出最推荐先做哪项和原因。领域词用 `GLOSSARY.md` 的命名，架构词用 `codebase-design` 的命名。与 ADR 冲突时，只在摩擦大到值得重开该决定的情况下提出，并一眼标出冲突和理由。完整脚手架见 [HTML-REPORT.md](https://github.com/mattpocock/skills/blob/dc4eb4d7e5e8c7a6720fb10d7823984ad11b49bf/skills/engineering/improve-codebase-architecture/HTML-REPORT.md)。

此时不要提接口。展示后让用户选一个深入。

## 三、追问取舍

用户选定后，分别调用 `grilling`、`domain-modeling`，逐项厘清约束、依赖、深模块形态、seam 后方适合容纳的复杂度和应该保留的测试。

- 给一个关键概念命名而术语表还没记录时，按 `domain-modeling` 格式补术语；没有文件则按需创建。
- 澄清已有术语时，现场更新术语表。
- 用户因一个后续决策不能忽略的理由否决候选时，可问要不要记录 ADR，以免以后重复提出。应只记录未来探索需要的决定，不记录短期偏好或显而易见的结论。
- 需要探索接口备选时，才调用 `codebase-design`，采用其并行设计两版的子 Agent 方法。
