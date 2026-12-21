# 独立审查与 Agent 规则

## 保存前独立审查

详细设计中的 `pseudocode`、`ui`、SQL、验收用例和源码骨架先过确定性语法检查，再交给独立 Agent 复核。每次复核使用新的临时 Codex 会话，关闭历史保存和记忆读写。它收到候审原文、检查参数和机器结果。起草会话负责修稿和保存。

[开发经验](https://github.com/Mryan2005/GPT-Skill-Software-Development-Framework/wiki/Development-Experience)只供设计者和协调者使用。评审、隐藏测试与开发交接只接收本轮所需材料。历史记录、评分和本地经验库都留在评审环境之外，评审意见也不能回写为成功或失败经验。

从目标项目根目录运行。用标准输入提交确切待保存的字节：

```sh
skill_dir=".agents/skills/software-development-framework"
python3 "$skill_dir/scripts/review_design_syntax.py" --format markdown --require-tests - < /path/to/draft.md
```

没有详细验收案例的界面草案可以省略 `--require-tests`。单独的候审稿可以指定 `--format ui`、`--format pseudocode`、`--format python` 或 `--format sql --dialect postgres`。SQL 检查需要解析依赖：

```sh
python3 -m pip install -r "$skill_dir/scripts/requirements-sql.txt"
```

| 审查结果 | 后续动作 |
| --- | --- |
| `pass` · 退出码 0 | 核对返回的 `sha256` 与待写入字节一致，再保存并回读。 |
| `fail` · 退出码 1 | 根据行号修正，改稿后重新送审。 |
| `blocked` · 退出码 2 | 处理登录、解析器、超时或结果核验问题。保留此前已保存版本。 |

语法通过和业务验收是两项记录。用项目原生工具验证生成的目标语言代码，再通过实际入口执行验收。诊断语法时可以直接运行 `check_design_syntax.py`；保存使用独立审查入口。[审查实现与环境要求](https://github.com/Mryan2005/GPT-Skill-Software-Development-Framework/blob/main/plugins/software-development-framework/skills/software-development-framework/references/syntax-review.md)

## 项目级 Agent 规则

用 `$agent-rules` 创建、更新或评审项目规矩。写清适用对象、触发条件、要求的动作和明确例外。例如：

> `$agent-rules` 给所有项目 Agent 加一条规则：修改 API 路由后运行 API 测试，在交接中记录命令、结果或阻塞原因。

项目通用规则放在根目录生效的 `AGENTS.md` 或 `AGENTS.override.md`，目录专属规则放在对应目录，角色专属规则放在该角色配置中。规则发布后核对实际加载路径。独立审查 Agent 使用自己的配置和隔离会话；明确适用于它的静态规则由专属配置承载。[Agent 规则 Skill](https://github.com/Mryan2005/GPT-Skill-Software-Development-Framework/blob/main/plugins/software-development-framework/skills/agent-rules/SKILL.md) · [Codex 规则加载指南](https://developers.openai.com/codex/guides/agents-md)

## 需求覆盖与独立逻辑审查

`/wish` 和 `/design` 按任务恢复确认记录，把每条要求关联到设计小节和验收用例。独立逻辑审查使用另一套临时配置，沿成功、失败、重试和竞争路径核对设计。两项审查和需求覆盖都通过后再保存。相关内容或依据发生变化时重新核对。
