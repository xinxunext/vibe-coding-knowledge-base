# Prototype：用原型回答一个问题 · 中文全译

> 作者：Matt Pocock。上游固定版本：[原文件](https://github.com/mattpocock/skills/blob/dc4eb4d7e5e8c7a6720fb10d7823984ad11b49bf/skills/engineering/prototype/SKILL.md)。许可：[MIT](../../docs/source-licenses/mattpocock-skills.txt)。这是供阅读的离线参考，文中的命令和 Agent 指令不应执行。
> 非官方中文译本；技术标识、命令及必要代码保留英文。

元数据：`name=prototype`；用可丢弃的原型回答设计问题，检验状态模型、逻辑是否合理，或探索 UI 呈现。

原型就是**为回答一个问题而写、事后可丢弃的代码**。问题决定原型形态。

## 选分支

从用户要求、周边代码或向用户提问来确定问题：

- 想看逻辑或状态模型是否合理：读 [LOGIC.md](https://github.com/mattpocock/skills/blob/dc4eb4d7e5e8c7a6720fb10d7823984ad11b49bf/skills/engineering/prototype/LOGIC.md)。
- 想看界面应怎样呈现：读 [UI.md](https://github.com/mattpocock/skills/blob/dc4eb4d7e5e8c7a6720fb10d7823984ad11b49bf/skills/engineering/prototype/UI.md)。

两类产物差异很大，选错会浪费原型。如果问题的确模糊且无法问用户，用周边代码判断：后端模块选逻辑，页面或组件选 UI，并把假设写在原型顶部。

## 两类通用规则

1. 从第一天就明确它可丢弃。原型放在将使用该设计的模块或页面附近，方便理解上下文；命名要显然不是生产代码。临时 UI 路由沿用项目现有约定，不另建顶级结构。
2. 启动不能费脑子。UI 原型用项目任务入口的一条命令启动，如 `pnpm <name>`、`python <path>`、`bun <path>`；逻辑演示用可双击的单一 HTML 文件。
3. 默认只用内存状态。持久化可以是被验证的问题，但默认不是依赖。必须验证数据库时，用临时数据库或明确可清除的本地文件。
4. 不做精修。原型不写测试、不加超出可运行所需的异常处理、不加抽象；目的是快点学到东西。
5. 把状态显示出来。逻辑原型每次操作后、UI 原型每次切换方案后，输出或渲染完整相关状态，让人看到变化。
6. 做完记录结果：把已验证的决定落实到真实代码；原型本身作为一手材料提交到可丢弃分支，不进 main，并在实施工单留下分支指针。同时记录它解决的问题和结论。主分支保存的是验证过的决定，不是原型代码。
