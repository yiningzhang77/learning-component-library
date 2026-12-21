# Vocabulary Camp · Stage 索引

| Stage | 参照来源 | 应用边界 |
|---|---|---|
| 00 定稿读取 | 流程说明；无独立组件 | 只按生词本的指定顺序读取已定稿；新词入册是另一状态。 |
| 01 Chunk Reconstruction | lexeme 原卡、cluster：拼块 UI 与拼块历史 | 保留选择、检查和重试；拼块不是句法树。 |
| 02 Active Syntax | lexeme 原卡、cluster：括号输入和实时预览；Lincoln 的早期实现 | 保留学生原始作答，左右括号对齐；预览不替学生改正。 |
| 03 Understand | [交接提示词及回答样例](../prompts/02-to-03.md) | 先批改讲解、再串回整句、最后按作答补讲；不硬做成独立组件。 |
| 04 Integrated Diagram | lexeme 原卡、cluster：`phase === diagram` 对应界面与共用词坐标 | 原文可见；逐字回显初始留空，填词只回原位。输入区按 Chunk 容器横排、每词一格。 |
| 05 Lexical Anatomy | lexeme、cluster 的词义小图和释义教学结构 | 仅有新辨析时用；旧原型次序不是现行次序。 |
| 06–08 三轮默写 | lexeme、cluster：`recall`、level、共用 SVG 和作答记录 | 同一卡双支架 → 单支架 → 无支架；条件和占位不得透答案。 |
| 09 Revisit | lexeme、cluster：`explain`／回看与教师报告 | 三轮后回看同一张图，保留原始作答；拼写、改写与漏项分开。 |
| 10 批量导出与复测 | Lincoln v0.1：容器、记录和乱序复测 | 只参考旧版容器；当前按第一轮实际卡点起手，不能继承旧版固定双支架。自适应规则目前为规范，不是这个旧文件中已经实现的功能。 |

## 找代码

- [lexeme](../sources/p001-v0.2-lexeme.genui.txt) 与 [cluster](../sources/p001-v0.2-cluster.genui.txt)：优先保留文件顶端的 `chunks`、`ranges`、`spans` 与共享状态；再找 `Integrated Diagram`、`Scaffold Fading`、`Revisit` 对应区块。单独复制界面片段不能得到完整可运行卡。
- [Lincoln v0.1](../sources/p001-v0.1-lincoln-batch.genui.txt)：查看复测和记录导出；不作当前视觉标准。

## 新增分支实跑来源

[查看按 Stage 整理的「搬入第二章」分支](DIALOGUE-BRANCH.md)，包括已认可的分段交接和 Understand 示例。
