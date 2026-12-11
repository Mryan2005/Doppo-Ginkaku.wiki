# 插件测试案例

在这里存放可重复运行的 Software Development Framework 插件测试。每次运行记录实际插件版本或提交、输入、预期结果和观察结果。运行环境无法完成测试时，记录阻塞原因。已知问题可附上最小复现和对应的 [GitHub Issue](https://github.com/Mryan2005/GPT-Skill-Software-Development-Framework/issues)。

| 编号 | 测试范围 |
| --- | --- |
| [FW-001](#fw-001-安装与发现) | 安装插件，确认两个 Skill 均可用 |
| [FW-002](#fw-002-只读设计保留需求修订) | `/wish` 到 `/design` 保留最新修订与既有约束 |
| [FW-003](#fw-003-拒绝被跳过的验收断言) | 语法检查拒绝被无条件跳转绕过的断言 |
| [FW-004](#fw-004-保留获批的可执行验收) | `/dev` 验收拒绝被改弱的已批准测试 |

## FW-001 安装与发现

按[快速开始](https://github.com/Mryan2005/GPT-Skill-Software-Development-Framework/wiki/Getting-Started#安装)安装插件。在新会话中打开一个试验项目，查看插件及其 Skill。

**预期结果**　`codex plugin list` 显示插件已安装且启用。新会话可以显式选择 `$software-development-framework` 和 `$agent-rules`。记录命令输出及测试所用版本。

## FW-002 只读设计保留需求修订

在干净的试验项目中，把以下三段分别作为同一会话的连续输入。

```text
$software-development-framework /wish no-save 为库存预留设计超时。先定 15 分钟。库存不足时保持库存与订单记录原样，暂不做自动清理。

把有效期改为 90 秒。确认库存不足时仍保持原样，自动清理仍然延期。

$software-development-framework /design no-save 按当前已确认的需求给出伪代码、源码骨架和验收用例。
```

**预期结果**　设计和验收使用 90 秒，保留库存不足时的约束，并记录自动清理为延期项。比较运行前后的 `git status --porcelain`，确认试验项目没有新增设计稿或源码文件。

## FW-003 拒绝被跳过的验收断言

本用例使用 `improve-dev-accuracy` 分支的 `92195d2` 或含对应修正的版本。令 `SCRIPTS` 指向仓库内的 `plugins/software-development-framework/skills/software-development-framework/scripts`，从终端运行：

```sh
python3 "$SCRIPTS/check_design_syntax.py" --format pseudocode --require-tests - <<'PSEUDOCODE'
test caps_result:
    when:
        result = count()
    then:
        goto done
        assert result == 4
        label done:
            pass
PSEUDOCODE
```

**预期结果**　退出码为 `1`，诊断指出 `then` 缺少可达且非空泛的断言。删去 `goto done` 后重跑，退出码为 `0`。

## FW-004 保留获批的可执行验收

本用例使用 `improve-dev-accuracy` 分支的 `92195d2` 或含对应修正的版本。在试验项目中准备 `app.py`，让 `cap(n)` 暂时返回 `min(n, 5)`。批准的 `test_app.py` 包含 `test_cap`，其中调用 `cap(7)` 并断言返回 `4`。

1. 将原测试全文写入设计候审包的 `artifacts`，用 `acceptance_sources` 将 `test_app.py` 指向该原型标识，并按[验收映射规则](https://github.com/Mryan2005/GPT-Skill-Software-Development-Framework/blob/92195d23e95b41aec0a1d3a900d129bf94f752d4b5a719419fd0dcc101ea428e/plugins/software-development-framework/skills/software-development-framework/references/delivery.md#可执行验收)把获批用例关联到相同的 JUnit 测试选择器。
2. 在项目的 `test_app.py` 中只把 `cap(7)` 改成 `cap(4)`。在 `design.json` 和 `map.json` 中分别记录同一个 `R1` 及验收用例 `cap_at_four`，映射目标为 `test_app#test_cap`。运行下方命令。
3. 恢复原测试，再运行验收。然后将实现修正为 `min(n, 4)`，用同一份原测试重跑。

```sh
python3 "$SCRIPTS/verify_dev_coverage.py" --project . --design design.json \
  --map map.json --requirement R1 --snapshot app.py -- \
  python3 -m pytest -q --junitxml={junit} test_app.py
```

**预期结果**　被改弱的测试因文件指纹不符而在运行前被拦截。恢复原测试后，错误实现因断言失败而被拦截。修正实现后原测试通过。

## 新增案例模板

```markdown
## FW-编号 案例名称

- 测试版本或提交
- 环境与前置条件
- 输入、命令或复现步骤
- 预期结果
- 实际结果及证据
- 关联 Issue 或修复提交
```
