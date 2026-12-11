# 测试验收语句手册

[返回语句手册](https://github.com/Mryan2005/GPT-Skill-Software-Development-Framework/wiki/Statement-Reference)

验收用例写在 `pseudocode` 围栏里，可以与业务逻辑放在同一个设计小节。用例标识应映射到生成的目标语言测试，开发时按标识记录实际结果。

| 语句 | 什么时候用 | 例子 |
| --- | --- | --- |
| `test <标识>:`、`测试 <标识>：` | 新建顶层用例。每个设计稿中的标识应唯一。 | `test rejects_negative_quantity:` |
| `given:`、`准备：` | 可选。写固定输入、初始状态、试验数据和受控依赖。 | 准备库存为 1 的测试商品。 |
| `when:`、`执行：` | 必填。写触发被测逻辑的动作，以及要取得的结果或错误。 | 调用结账接口并记录返回的订单 ID。 |
| `then:`、`验证：` | 必填。写预期结果与最终状态。 | 核对订单已提交且库存减少。 |
| `assert <表达式>` | 写可直接映射到测试框架的断言。 | `assert result == expected_id` |
| `验证 <可观察结果>。` | 用自然语言写清断言，也可夹写表达式。 | 验证 `error_type is OutOfStock`。 |

阶段按准备、执行、验证排序。省略准备时从执行开始。验证阶段至少有一项明确断言。错误案例写明错误类型和失败后状态；界面案例写明操作方式与可观察结果。

```pseudocode
test saves_committed_order:
    given:
        fixture = prepare_checkout()
    when:
        order_id = fixture.checkout.submit(fixture.request)
    then:
        assert fixture.store.load(order_id) is not None
        验证库存按请求数量扣减。

测试 回滚时库存保持不变：
    准备：
        库存为 1，将订单写入配置为抛出 OrderWriteFailed。
    执行：
        提交订单并捕获错误。
    验证：
        验证 `error_type is OrderWriteFailed`。
        验证订单表为空，库存仍为 1。
```

也可把 `SQL[postgres]`、`类SQL[postgres]`、`P(sem)` 和其他行为语句写进对应阶段。例如，准备隔离的数据，执行删除，验证级联后的记录；或先让一个线程取得信号量，再验证竞争线程只有在归还许可后进入。[SQL 示例](https://github.com/Mryan2005/GPT-Skill-Software-Development-Framework/wiki/SQL-Statements) · [P/V 验收示例](https://github.com/Mryan2005/GPT-Skill-Software-Development-Framework/wiki/Synchronization-Statements)

语法检查用 `--require-tests` 要求候审详细设计至少包含一个用例，检查阶段顺序、断言和重复标识。生成目标语言测试时，如有未完成的骨架，应明确标记待实现。开发完成后通过项目支持的入口运行并附上证据。[Framework 验收规范](https://github.com/Mryan2005/GPT-Skill-Software-Development-Framework/blob/main/plugins/software-development-framework/skills/software-development-framework/references/design-acceptance.md)
