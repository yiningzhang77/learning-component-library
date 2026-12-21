# 「分支 · 搬入第二章」实跑来源

只收助手生成的可复用交互与教学示例。没有整份对话、用户消息、附件、原始作答或答后反馈表。以下是新增参照，不是全量替换。

| 阶段 | 本分支原件 | 用法与限制 |
|---|---|---|
| 连贯训练 | [determinative 连贯版](../sources/dialogue-branch/determinative-continuous.genui.txt) | 用户认可连续推进、讲解和小测验。完整卡保留共用状态与坐标；旧编号、括号缩进和复测行为不当成现行标准。 |
| 01 拼图 | [pronoun 分段卡](../sources/dialogue-branch/pronoun-stage01-puzzle.genui.txt) | 单独发 Stage 也可保留可点选排序和检查，完成再进入下一条。 |
| 02 → 03 | [pronoun 交接卡](../sources/dialogue-branch/pronoun-stage02-handoff.genui.txt)、[交接提示词](../prompts/02-to-03.md) | 提交原答而不替学生改；仅有提交预览，不是实时递归渲染。实时预览仍参照 lexeme 原卡。 |
| 03 | [Understand 原回答选段](../examples/pronoun-stage03-understand.genui.txt) | 原样保留讲完后回到整句的那一段。没有纳入个体批改或把 that 标为主语的旧答法。 |
| 04 | [determinative 连贯卡的 04 段](../sources/dialogue-branch/determinative-continuous.genui.txt) | 主范本只取 04 与必要的共用坐标和状态；按现行 Doc 验收。pronoun 暂无符合全套标准的新实现。 |
| 05–09 | 连贯版内已有讲解、支架及回顾代码 | 当前以新版流程说明为准，05 按需。pronoun 分段版在本次导出中未完成这些步骤。 |
| 10 | [单词复测规范](10-single-word-review.md) | 当前改为按范围一次一词，自选支架；旧批量做法不再作为前提。本分支没有新增已验收的单词复测组件。 |

`.genui.txt` 是对话交互源码，不是独立 HTML。未重新运行对话组件。
