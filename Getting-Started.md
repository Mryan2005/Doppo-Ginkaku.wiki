# 快速开始

## 安装

注册仓库市场并安装插件，然后在目标项目中打开 Codex。

```sh
codex plugin marketplace add Mryan2005/GPT-Skill-Software-Development-Framework --ref main
codex plugin add software-development-framework@mryan2005-framework
```

`software-development-framework` 负责开发工作流，`agent-rules` 负责制定和维护项目 Agent 的规则。`theme-design` 设置项目主题，`project-map` 生成[项目地图](https://github.com/Mryan2005/GPT-Skill-Software-Development-Framework/wiki/Project-Map)。保存详细设计时需要 Python 3.10 或以上、Codex CLI 和可用的审查登录。SQL 检查还需要安装仓库声明的解析依赖。[安装与维护说明](https://github.com/Mryan2005/GPT-Skill-Software-Development-Framework#安装) · [审查前置条件](https://github.com/Mryan2005/GPT-Skill-Software-Development-Framework/wiki/Review-and-Agent-Rules)

## 使用门槛

| 基础 | 在 Framework 中的用途 |
| --- | --- |
| UML 用例图 | 定清参与者、用例和系统边界，理解关联、包含和扩展。 |
| C 的 `goto` | 跟踪函数内的标签、跳转、错误处理与清理路径。 |
| Python | 读写采用缩进、函数、分支、异常和 `with` 的伪代码。 |
| Java 的类设计 | 拆分接口、对象职责、状态归属和依赖。 |
| SQL 与关系数据库 | 设计增删改查、建表、主外键、事务与级联。 |
| 操作系统 P/V | 使用信号量保护临界区，核对异常路径是否释放许可。 |

## 工作流

启用 `$software-development-framework` 后可以直接用自然语言要求修改。Framework 根据影响范围、风险和复杂度[自动选择开发模式](https://github.com/Mryan2005/GPT-Skill-Software-Development-Framework/wiki/Development-Modes)。需要固定本轮流程时，用 `/dev quick`、`/dev standard` 或 `/dev rigorous` 后接任务。

| 入口 | 交付 |
| --- | --- |
| [`/project-map`、`/project-map 2d`](https://github.com/Mryan2005/GPT-Skill-Software-Development-Framework/wiki/Project-Map) | 生成 3D 或 2D 开场的离线 HTML 地图，打开后可随时切换。 |
| `/init` | 核对项目规则、运行入口、测试及发布路径。 |
| `/wish` | 澄清使用场景和验收条件。界面愿望可以先做低代码界面草案。 |
| `/design`、`/design review` | 形成或评审详细设计，核对伪代码、目标语言骨架与验收案例。 |
| `/approve <需求或设计>` | 按项目约定记录用户明确批准的范围和设计修订。 |
| `/dev [模式] <任务>`、`/preview <功能>` | 省略模式时自动选择。预览只展示现有实现。 |
| [`/verify`](https://github.com/Mryan2005/GPT-Skill-Software-Development-Framework/wiki/Verification-and-Evaluation) | 从原始需求独立复测真实行为和受影响的旧功能，区分实际执行与回放。 |
| [`/eval`](https://github.com/Mryan2005/GPT-Skill-Software-Development-Framework/wiki/Verification-and-Evaluation) | 做两组配对或四组多轮盲测，对比准确率、回归、返工和总 Token。 |
| [`/merge`、`check`、`review`、`status`、`policy`](https://github.com/Mryan2005/GPT-Skill-Software-Development-Framework/wiki/Framework-Approvals) | 预检、独立审查、审批进度与获授权的合并。需要单独配置 GitHub App。 |
| `/status`、`/resume` | 核对进度、验证依据、阻塞与下一步。 |
| `/version`、`/version plan`、`/version goal` | 查阅或按明确指令调整版本规划和交付目标。 |
| `/release <版本>` | 核对发布授权与验收证据，按项目路径发布并确认结果。 |

从一个具体改动开始：

1. 用 `$software-development-framework /wish no-save 我想在订单列表加个筛选栏` 明确用户操作和预期结果。
2. 用 `$software-development-framework /design 细化订单筛选的界面、提交和错误处理` 形成详细设计。需要评审时，使用 `/design review`。
3. 依据项目审批规则确认设计后，使用 `$software-development-framework /dev 按已确认的订单筛选设计实现并验收`。记录所使用的设计小节、运行的检查和结果。

源码骨架优先使用项目指定的原型目录。缺少该目录时，设计稿用代码块展示；`no-save` 则在回复中展示。发布和部署仍按当前请求与项目授权执行。[完整入口与工作流规则](https://github.com/Mryan2005/GPT-Skill-Software-Development-Framework/blob/main/plugins/software-development-framework/skills/software-development-framework/SKILL.md)

## 多轮需求与反馈

普通模式将已确认的原句、范围和例外记入项目外的本地清单。`/design` 继承 `/wish` 清单，交付前核对需求、设计和验收的对应关系。`no-save` 将完整清单附在回复中。用「报告SoftwareDevelopmentFramework插件问题」生成可复制的草稿，由你在 GitHub 提交。[Issue 表单](https://github.com/Mryan2005/GPT-Skill-Software-Development-Framework/issues/new/choose)
