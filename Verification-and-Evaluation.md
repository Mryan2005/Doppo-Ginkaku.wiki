# 完成核验与准确率评估

想知道这次开发有没有漏项，用 `/verify`。想知道同一组任务启用插件后表现如何，用 `/eval`。可以直接把这些请求发给已启用的 `$software-development-framework`。

## 核验当前交付

```text
/verify 按上面的原始需求查一遍，特别看收藏失败和刷新后的状态
/verify 核对任务的最新修订，逐条列出通过、失败、未验证和暂缓项
/verify no-save 只核对目前已有的证据，不执行写入操作
```

Framework 先恢复完整需求，包括后续改口、否定条件和例外。没有任务编号时，可直接沿用本次对话中能恢复的原句。它会查看实际入口、代码差异和调用方，再核验每条需求。

例如「收藏失败时不能显示为已收藏，刷新后也不能出现该收藏」。若只检查了点击失败的提示，还需要验证按钮状态以及刷新后的列表。已有测试全绿也不能据此宣称整条需求完成。

| 核对内容 | 通过依据 |
| --- | --- |
| 用户要求 | 原句、最新确认含义、范围与修订一致。延期和排除另列。 |
| 实际行为 | 对应入口和断言确实执行。自动化从本轮报告和映射重算，手工检查列操作、预期、实际和证据位置。 |
| 当前版本 | 文件、依赖、测试快照和设计交接仍然有效。 |
| 独立性 | 沿用 [Quick、Standard 或 Rigorous](https://github.com/Mryan2005/GPT-Skill-Software-Development-Framework/wiki/Development-Modes) 的验收要求。严格模式还会核对隐藏测试与两位独立评审。 |

`pass` 表示核验范围内的要求有通过证据。`fail` 表示有实际失败。`blocked` 表示存在未确认项、漏测、证据过期或必要评审缺失。单独核验只报告，继续修复时再发出开发请求。

[核验命令和回执格式](https://github.com/Mryan2005/GPT-Skill-Software-Development-Framework/blob/main/plugins/software-development-framework/skills/software-development-framework/references/verify.md)

## 评估插件带来的变化

```text
/eval 使用仓库的词典联想样例，分别用原生 Codex 和启用 Framework 的 Codex 完成一次
/eval 用这个项目最近的三个缺陷，在各自修复前的版本上做三轮配对评估
```

1. 提前确定题目、起始代码、原始需求和独立评分测试。[词典样例](https://github.com/Mryan2005/GPT-Skill-Software-Development-Framework/tree/main/benchmarks/dictionary) 包含一题、四条需求和七个检查，适合校准流程。评估真实项目时优先使用独立保留、没有见过答案的任务。
2. 同一题的两组使用相同的模型、工具、预算和起始文件，在全新会话独立实现。两边都看不到评分材料或另一边的答案。每轮交换先后次序。
3. 在隔离环境对两个实现运行同一批评分用例。先验证成对记录、起始材料和评分条件。缺少一组、测试漏跑、评分用例发生变化时明确报告评估不完整。
4. 同时看两种通过率和退步案例。需求通过率按满足全部断言的需求计，整题通过率按满足全部需求的任务计。两组用同一分母。差值为启用组通过率减去基线组通过率，单位为百分点。

假设同一批 20 条需求里原生 Codex 通过 15 条，启用插件后通过 17 条。两组分别为 75% 和 85%，差值为 **+10 个百分点**。这只是计算示例。应同时列出哪些需求由失败变为通过，哪些由通过变为失败。重复做同一道题不能代替更多独立题目。

评分器会固定题集、插件内容、测试命令和实验配置。会话隔离与实际启用状态需要用宿主记录核对。评估需要额外的独立开发会话和测试资源，`no-save` 只分析已有材料。运行命令、测试报告等可能含项目信息，保留在隔离的本机目录。

[配对实验与评分器说明](https://github.com/Mryan2005/GPT-Skill-Software-Development-Framework/blob/main/plugins/software-development-framework/skills/software-development-framework/references/eval.md)
