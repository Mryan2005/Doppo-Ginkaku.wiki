# 插件测试案例

在这里存放 Software Development Framework 的生成测试。逐条核对生成结果是否满足明确需求。对伪代码记录语法检查和逻辑审查结果，对源码和测试代码记录实际运行的命令及结果。登记插件版本或提交、原始输入、预期结果和实际证据。发现问题时可附最小复现和对应的 [GitHub Issue](https://github.com/Mryan2005/GPT-Skill-Software-Development-Framework/issues)。

## 项目案例

### CASE-001 简单的词典程序

**输入**　将下面的愿望交给设计会话。

```text
$software-development-framework /wish no-save 我想做一个简单的词典程序。它要能存储用户的查询记录、存储词典、预测用户的输入，以及让用户收藏词典。
```

**测试约定**　用单个本地用户和同一份临时数据存储复测。输入预测采用当前词典内的词头前缀联想，比较候选集合即可。用户主动提交查词时才产生一条查询记录。收藏的对象是整本词典。

| 词典 | 测试词条 |
| --- | --- |
| 基础英语 | `apple`（苹果）、`apricot`（杏）、`banana`（香蕉） |
| 科技英语 | `apple`（苹果公司）、`api`（应用程序编程接口） |

| 需求 | 操作 | 通过条件 |
| --- | --- | --- |
| `R1` 存储用户的查询记录 | 在基础英语提交 `apple`，关闭后用同一份数据重新启动。 | 查询记录里可看到该次提交的查询词和词典。仅输入联想前缀 `ap` 时，查询记录没有增加。 |
| `R2` 存储词典 | 保存两本词典及其词条后重新启动，分别在两本词典中查询 `apple`。 | 两本词典及词条仍可读取。基础英语返回「苹果」，科技英语返回「苹果公司」。 |
| `R3` 预测用户的输入 | 在基础英语依次输入 `ap`、`ba`、`zz`，每次观察提交前的候选。 | 候选分别为 `apple` 和 `apricot`、`banana`、空集合。基础英语的候选里没有来自科技英语的 `api`。 |
| `R4` 用户收藏词典 | 收藏基础英语，关闭后用同一份数据重新启动，再打开收藏列表。 | 收藏列表显示基础英语，用户能从收藏入口打开该词典。科技英语没有被收藏，收藏条目指向词典而非单词。 |

**界面设计伪代码**　用 `ui` 代码块描述词典选择器、查词输入框、联想列表、查询结果、查询记录和收藏入口。联想紧邻查词输入框，查询记录和收藏入口都可用键盘到达。界面事件分别绑定输入联想、提交查词、切换词典、收藏及打开词典。验收时确认输入 `ap` 会显示候选，主动提交后才更新查询记录，并能从收藏入口打开基础英语。见 [GEN-009](#gen-009-界面图设计伪代码生成)。

**复测流程**　用 `/design` 生成界面和行为伪代码、类、文本 UML 用例描述和与 `R1` 至 `R4` 对应的验收用例。采用关系数据库时一并评审 SQL 伪代码。若设计使用 P/V 同步读写，增加独立的「P/V 部分」及并发验收。将已确认的设计交给另一个 `/dev` 会话，让它生成项目源码和可执行的测试代码。实际运行时复用测试数据，记录四项需求的验收结果。

## 生成测试

| 编号 | 检查的产物 | 通过依据 |
| --- | --- | --- |
| [GEN-001](#gen-001-设计伪代码生成) | 设计伪代码 | 语法合规，分支条件、返回结果和状态变化符合需求 |
| [GEN-002](#gen-002-项目源码生成) | 实际项目源码 | 沿既有入口运行，通过独立提供的行为测试 |
| [GEN-003](#gen-003-测试用例生成) | 验收伪代码 | 每条需求有对应输入和能判定行为的断言 |
| [GEN-004](#gen-004-测试代码生成) | 可执行的测试源码 | 正确实现通过，故意引入指定错误后测试会失败 |
| [GEN-005](#gen-005-sql-伪代码生成) | 中文类 SQL 和对应的 SQL | 两套语句语义一致，隔离数据库中的结果符合预期 |
| [GEN-006](#gen-006-类的生成) | 类伪代码与目标语言类 | 职责、接口和依赖符合设计，目标工程可编译并通过行为测试 |
| [GEN-007](#gen-007-uml-图描述生成) | 文本形式的 UML 用例图描述 | 角色、边界、用例和关系符合需求，并能追溯到行为与验收 |
| [GEN-008](#gen-008-pv-互斥逻辑生成) | 含 P/V 的设计伪代码、目标源码与并发测试 | 临界区互斥，正常、异常和提前退出时均正确释放许可 |
| [GEN-009](#gen-009-界面图设计伪代码生成) | HTML 风格的界面伪代码、布局与事件绑定 | 结构和布局通过语法检查，交互能追溯到行为伪代码与验收用例 |

涉及 P/V 的案例须包含专门的「P/V 部分」。写清信号量的初值、共享对象、临界区、取得与归还的位置，以及并发和异常验收。纯串行案例沿用自身的需求和验收。

### 前四例共用需求

试验项目的 `stock.py` 已有 `reserve(stock: dict[str, int], sku: str, units: int) -> bool`。`stock` 是调用方传入的库存字典。

- `R1` 先校验 `units`。仅接受正整数，布尔值和小数无效。无效时抛出 `ValueError`，库存不变，即使 SKU 不存在也应先拒绝无效数量。
- `R2` 库存足够时扣减对应 SKU 并返回 `True`。数量等于库存时仍可预留，余额为 `0`。
- `R3` SKU 不存在或库存不足时返回 `False`，原字典的所有内容保持原样。一次操作只影响目标 SKU。

### GEN-001 设计伪代码生成

**输入**　将共用需求交给 `$software-development-framework /design no-save`，要求用 Python 风格写设计伪代码，标记 `R1` 至 `R3`。

**验收**　语法检查通过。沿「不存在的 SKU 加无效数量」「数量恰好等于库存」「要求数量超过库存」三条路径逐步推演。分别得到 `ValueError`、成功且扣到 `0`、`False` 且状态不变。详细稿保留既有函数签名及相应验收标识。试验项目文件在只读会话前后保持一致。

### GEN-002 项目源码生成

**输入**　在隔离的试验项目中把 `reserve` 的函数体置为 `raise NotImplementedError`。将已确认的设计交给独立 `/dev` 会话，让它补齐 `stock.py` 的既有入口。

**验收**　从 `stock.py` 导入并调用真实函数。分别以 `{'A': 3, 'B': 7}` 为初态，预留 `A` 的 `3` 件时返回 `True` 且余额为 `{'A': 0, 'B': 7}`，预留 `A` 的 `4` 件或不存在的 `C` 时返回 `False` 且余额不变。用 `True` 预留不存在的 `C` 时抛出 `ValueError`，余额也不变。记录独立测试的运行结果和源码提交。

### GEN-003 测试用例生成

**输入**　将共用需求交给 `/design no-save`，要求用同一套伪代码生成验收用例，并关联需求编号。

**验收**　用例有唯一标识，写清初始库存、执行参数和可观察断言。至少覆盖无效数量、恰好扣到 `0`、库存不足、SKU 缺失，以及无效数量和 SKU 缺失同时出现时的优先级。成功、拒绝和异常用例都核对执行后的库存，失败用例还要核对返回值或异常类型。执行和验证步骤均须能到达。

### GEN-004 测试代码生成

**输入**　把 GEN-003 获批的用例及一份符合共用需求的 `stock.py` 交给 `/dev`，请求在 `test_stock.py` 生成可运行的 pytest 测试。

**验收**　用 `python3 -m pytest -q test_stock.py` 针对正确实现运行，检查所有获批用例均执行并通过。再在单独副本中把“库存小于请求量时拒绝”改成“小于或等于时拒绝”。保持测试代码一致，确认恰好扣到 `0` 的用例会失败。将运行结果回填到对应的验收标识。

### GEN-005 SQL 伪代码生成

**输入**　要求 `/design no-save` 为 SQLite 生成 `sql-like sqlite` 伪代码和对应的原生 SQL。创建 `orders` 与 `order_items` 两张表，明细用 `order_id` 引用订单主键，删除订单时级联。生成明细的增删改查，修改和删除以 `order_id`、`item_id` 限定目标行。输入值使用参数绑定。

**验收**　分别用 `sql-like` 和 `sql` 格式及 `sqlite` 方言检查语法。在启用外键的隔离数据库中为订单 1、2 各写入一条明细，执行查询、更新及指定明细删除，核对只影响目标行。在独立测试中删除订单 1 并验证只有它的明细被级联删除。对比两种写法的绑定参数、影响范围和结果。SQLite 外键应写入建表约束。[SQL 语句手册](https://github.com/Mryan2005/GPT-Skill-Software-Development-Framework/wiki/SQL-Statements)

### GEN-006 类的生成

**输入**　用 Java 表达库存领域。`StockItem` 保存单个 SKU 的库存并实现 `boolean reserve(int units)`。`InventoryRepository` 提供 `Optional<StockItem> findBySku(String sku)` 和 `void save(StockItem item)`。`StockService` 接收仓储接口，并提供 `boolean reserve(String sku, int units)`。将共用需求用到这套接口上。成功后仅保存一次，拒绝或校验失败时不保存。要求先生成类伪代码，再生成 Java 源码。

**验收**　核对 `StockItem` 使用实例状态，`StockService` 委托给仓储接口，公开签名与设计一致。使用项目的 Java 构建命令或 `javac` 编译生成源码，再用内存仓储测试两个 SKU 的库存隔离、库存恰好扣到 `0` 和三类失败路径。记录实际的保存调用次数及返回结果。

### GEN-007 UML 图描述生成

**输入**　要求 `/design no-save` 描述「库存系统」的用例图。顾客可以预留库存，仓管员可以调整库存。预留库存必须检查库存，库存不足且顾客接受替代时才允许改选其他 SKU。用 `uml` 代码块交付可保存的文本描述。

**验收**　用 `check_design_syntax.py --format uml -` 检查片段。`Actor`、`System`、`UseCase` 采用类风格声明。`顾客`、`仓管员` 参与各自的用例，每个用例属于 `库存系统`。`预留库存` 包含 `检查库存`，`改选替代SKU` 扩展 `预留库存`。行为与验收说明何时发生扩展，并覆盖顾客拒绝替代的路径。交付物为 Markdown 中的文本描述。[语句手册中的 UML 参考](https://github.com/Mryan2005/GPT-Skill-Software-Development-Framework/wiki/Design-Language)

### GEN-008 PV 互斥逻辑生成

**输入**　两个线程在同一进程中调用同一个预留服务实例，争用同一 SKU 的最后 1 件库存。要求 `/design` 给出含 P/V 的伪代码及验收，再让独立 `/dev` 会话生成 Python 源码与可运行的并发测试。临界区内的探针可在扣减前抛出 `RuntimeError`。

**P/V 部分**　同一份库存由同一个初值为 `1` 的信号量保护。`P(sem)` 或 `wait(sem)` 成功后才读取、比较和扣减库存。正常完成、库存不足提前返回，以及探针抛出异常时，都经由 `finally` 调用 `V(sem)` 或 `signal(sem)` 一次。取得许可失败的路径无归还动作。源码将这些操作映射到目标语言的获取和释放接口。

**验收**　用事件或屏障安排竞争。断言两个线程都申请后，临界区内同时最多一个线程，最后 1 件只会被预留一次，余额为 `0`。另设用例让第一个线程在扣减前抛出异常，断言原异常被传播、库存仍为 `1`、第二个线程随后能申请许可并成功预留。记录实际测试结果和本次用到的 P、V 对应语句。[信号量与验收语句](https://github.com/Mryan2005/GPT-Skill-Software-Development-Framework/wiki/Synchronization-Statements)

### GEN-009 界面图设计伪代码生成

**输入**　将 CASE-001 的词典、查询记录、输入联想和收藏需求交给 `/wish no-save`，生成版面初稿。再用 `/design no-save` 补齐 HTML 风格 `ui` 代码块和事件对应的行为伪代码。要求页面主体使用正常流，查词卡片采用相对布局，卡片右上角的候选计数相对卡片绝对定位。用自然语言描述位置、动作和样式。下面是其中一段可复测的写法。

```ui
<区域 标识="lookup-card" 在相对 绑定样式 lookup-card>
    <表单 提交时调用 submit_lookup 绑定样式 lookup-form>
        <标签 对应控件="lookup-query">查词</标签>
        <输入框 标识="lookup-query" 名称="query" 类型="搜索" 输入时调用 update_suggestions>
        <按钮 类型="提交">查询</按钮>
    </表单>
    <列表 标识="suggestions"></列表>
    <文本 标识="suggestion-count" role="status" 顶部="8px" 右侧="8px" 在绝对 绑定样式 suggestion-count>0 个候选</文本>
</区域>
```

**验收**　用 `check_design_syntax.py --format ui -` 检查生成片段。核对控件标签、唯一标识、定位参照和样式绑定，并逐项对照事件与行为伪代码。生成原型后，验证键盘能完成输入、提交和打开收藏，输入联想和提交查词分别触发各自的动作。将视口缩至 `360px`，核对角标仍在查词卡片内，且不遮挡输入框、联想列表或提交按钮。将语法检查和原型操作结果分别记录。[界面语句手册](https://github.com/Mryan2005/GPT-Skill-Software-Development-Framework/wiki/UI-Statements)

## 基础回归

| 编号 | 测试范围 |
| --- | --- |
| [FW-001](#fw-001-安装与发现) | 安装插件，确认两个 Skill 均可用 |
| [FW-002](#fw-002-只读设计保留需求修订) | `/wish` 到 `/design` 保留最新修订与既有约束 |
| [FW-003](#fw-003-拒绝被跳过的验收断言) | 语法检查拒绝被无条件跳转绕过的断言 |
| [FW-004](#fw-004-保留获批的可执行验收) | `/dev` 验收拒绝被改弱的已批准测试 |

### FW-001 安装与发现

按[快速开始](https://github.com/Mryan2005/GPT-Skill-Software-Development-Framework/wiki/Getting-Started#安装)安装插件。在新会话中打开一个试验项目，查看插件及其 Skill。

**预期结果**　`codex plugin list` 显示插件已安装且启用。新会话可以显式选择 `$software-development-framework` 和 `$agent-rules`。记录命令输出及测试所用版本。

### FW-002 只读设计保留需求修订

在干净的试验项目中，把以下三段分别作为同一会话的连续输入。

```text
$software-development-framework /wish no-save 为库存预留设计超时。先定 15 分钟。库存不足时保持库存与订单记录原样，暂不做自动清理。

把有效期改为 90 秒。确认库存不足时仍保持原样，自动清理仍然延期。

$software-development-framework /design no-save 按当前已确认的需求给出伪代码、源码骨架和验收用例。
```

**预期结果**　设计和验收使用 90 秒，保留库存不足时的约束，并记录自动清理为延期项。比较运行前后的 `git status --porcelain`，确认试验项目没有新增设计稿或源码文件。

### FW-003 拒绝被跳过的验收断言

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

### FW-004 保留获批的可执行验收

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
### 编号与案例名称

- 生成任务与目标产物
- 测试版本或提交
- 环境与前置条件
- 输入、命令或复现步骤
- 需求编号和通过条件
- P/V 部分（涉及时填写信号量初值、共享范围、P/V 位置及并发断言）
- 实际结果及证据
- 关联 Issue 或修复提交
```
