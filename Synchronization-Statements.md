# 事务、并发与 P/V 语句手册

[返回语句手册](https://github.com/Mryan2005/GPT-Skill-Software-Development-Framework/wiki/Statement-Reference)

## P/V 和 wait/signal

| 语句 | 含义 | 示例用途 |
| --- | --- | --- |
| `P(sem)` | 原子地获取一份许可。没有可用许可时等待。 | 获取共享资源的互斥许可。 |
| `wait(sem)` | `P(sem)` 的别名。 | 在进入临界区前等待许可。 |
| `等待信号量 sem` | 两种获取语句的中文写法。 | 在自然语言设计稿中写明等待的对象。 |
| `V(sem)` | 原子地归还一份许可，让等待者有机会继续。 | 退出临界区后释放许可。 |
| `signal(sem)` | `V(sem)` 的别名。 | 在清理代码中归还许可。 |
| `释放信号量 sem` | 两种释放语句的中文写法。 | 在自然语言设计稿中写明异常后也要释放。 |

每个操作独占一条语句，参数是一个信号量引用，例如 `P(gate)`、`wait(self.gate)` 或 `V(gates[resource])`。缺少参数、使用字面量、传入多个参数，或把操作结果用于赋值，均会触发语法错误。

### 互斥示例

互斥信号量初始有 **1 个许可**。所有竞争同一份共享状态的执行者都要使用同一个实例。成功取得许可后进入 `try`，在 `finally` 归还许可。

```pseudocode
class Counter:
    def __init__(self):
        self.gate = Semaphore(1)
        self.value = 0

    def increment(self):
        P(self.gate)
        try:
            self.value += 1
            return self.value
        finally:
            V(self.gate)
```

这个例子可将获取与释放换成 `wait(self.gate)` 和 `signal(self.gate)`，或使用两条中文语句。生成 Python 时可用共享的 `BoundedSemaphore(1)`，分别映射成 `acquire()` 和 `release()`。实际项目用与线程、进程或异步模型匹配的原语。

评审时核对所有访问入口都共享同一个信号量、所有成功获取后的退出路径都会释放，以及获取失败的路径不会释放。若设计要求公平性或超时，明确目标同步原语与失败行为。

## 事务与并行

| 语句 | 用途 |
| --- | --- |
| `with store.transaction() as tx:` | 标记原子操作边界。正常退出先提交，异常退出回滚，结果在提交成功后才能对外使用。 |
| `with parallel() as group:` | 启动彼此独立的只读分支，退出块前等待它们结束。 |
| `group.start(load, key)` | 声明一个只读分支，其结果在汇合后使用。 |

```pseudocode
def prepare_order(order_id):
    with parallel() as group:
        summary = group.start(orders.read, order_id)
        price = group.start(pricing.quote, order_id)

    用 summary 和 price 生成订单预览。

def finalize_order(order_id):
    with store.transaction() as tx:
        tx.reserve_stock(order_id)
        receipt = tx.mark_committed(order_id)
    return receipt
```

并行结果对应声明顺序，多个分支失败时传播声明顺序中的第一个错误。并发写入使用项目的锁、事务或约束，并验收目标最终状态。`goto` 不跨越事务或并行块，也不能绕开互斥释放路径。

## 竞争与异常验收

```pseudocode
test critical_section_is_exclusive:
    准备：
        创建一个初始许可为 1 的共享信号量和两个线程。
        用事件控制首个线程退出临界区的时机。
    执行：
        首个线程取得许可并停住，让第二个线程开始等待。
        记录第二个线程是否在首个线程释放前进入，再放行首个线程。
    验证：
        验证第二个线程在释放前没有进入，释放后可以进入。

test permit_is_released_after_error:
    准备：
        两个执行者共享同一个信号量，首个执行者进入后会抛出 RuntimeError。
    执行：
        捕获首个执行者抛出的错误，让第二个执行者尝试进入。
    验证：
        验证原异常得到传播，第二个执行者在测试超时前进入。
```

语法检查验证操作名称、参数形式和结构。临界区是否互斥、异常后能否继续以及事务是否回滚，通过目标项目的实际测试确认。[Framework 信号量语义](https://github.com/Mryan2005/GPT-Skill-Software-Development-Framework/blob/main/plugins/software-development-framework/skills/software-development-framework/references/design-semaphore.md) · [Python 信号量参考](https://docs.python.org/3/library/threading.html#semaphore-objects)
