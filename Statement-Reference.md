# 语句手册

按任务查找写法。每页列出 Framework 的语句、使用时机、示例及保存检查的范围。

| 要写的内容 | 手册 |
| --- | --- |
| 引入、类、函数、赋值、分支、循环、异常、跳转、行内代码 | [行为伪代码](https://github.com/Mryan2005/GPT-Skill-Software-Development-Framework/wiki/Behavior-Statements) |
| 中文 HTML 标签、表单、相对与绝对布局、事件引用 | [界面语句](https://github.com/Mryan2005/GPT-Skill-Software-Development-Framework/wiki/UI-Statements) |
| 原生 SQL、中文类 SQL、增删改查、建表、外键、索引和级联 | [SQL 语句](https://github.com/Mryan2005/GPT-Skill-Software-Development-Framework/wiki/SQL-Statements) |
| `P/V`、`wait/signal`、中文信号量语句、事务和并行汇合 | [事务、并发与 P/V](https://github.com/Mryan2005/GPT-Skill-Software-Development-Framework/wiki/Synchronization-Statements) |
| `test`、准备、执行、验证、断言和源码测试映射 | [测试验收](https://github.com/Mryan2005/GPT-Skill-Software-Development-Framework/wiki/Acceptance-Statements) |

## 写在哪个代码块里

| 围栏或检查格式 | 内容 |
| --- | --- |
| `pseudocode` | 行为、事件处理、测试用例、信号量和行内 SQL。 |
| `ui` | HTML 风格或中文界面语句。 |
| `sql <方言>` | 多行原生 SQL。 |
| `sql-like <方言>` | 每行一条的中文类 SQL。 |
| `python` | 目标语言是 Python 时的源码和测试骨架。 |
| `--format markdown` | 用一个入口检查包含上述围栏的设计文档。 |

详细设计在保存前用 `--require-tests` 检查验收结构，并提交独立语法审查。原生 Python、HTML、CSS 与数据库方言的完整语言参考，见各主题页的标准或官方文档。

工作流入口、组合用法和完整例子见[快速开始](https://github.com/Mryan2005/GPT-Skill-Software-Development-Framework/wiki/Getting-Started)、[使用示例](https://github.com/Mryan2005/GPT-Skill-Software-Development-Framework/wiki/Examples)和[审查流程](https://github.com/Mryan2005/GPT-Skill-Software-Development-Framework/wiki/Review-and-Agent-Rules)。

## 文本 UML

[UML 角色、系统边界与用例](UML-Statements)覆盖 `Actor`、`System`、`UseCase`，以及参与、属于、包含和扩展关系。
