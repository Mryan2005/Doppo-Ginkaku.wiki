# 行为伪代码语句手册

[返回语句手册](https://github.com/Mryan2005/GPT-Skill-Software-Development-Framework/wiki/Statement-Reference)

把行为放在 Markdown 的 `pseudocode` 围栏里。用空格缩进，结构语句一行一条，块标题带冒号。示例向 Codex 表达设计，再由目标项目的语言和接口落地。

## 引入与声明

| 写法 | 用途 |
| --- | --- |
| `引入 Protocol、AbstractContextManager` | 只写需要的名称，按目标仓库和标准库解析唯一来源。 |
| `从 dataclasses 引入 dataclass` | 明确指定来源，适用于同名符号或确定依赖。 |
| `from typing import Iterable as Items` | 使用 Python 风格的成员引入和别名。 |
| `import types as runtime_types` | 引入模块，可用 `as` 起别名。 |
| `class OrderStore(Protocol):` | 声明接口或类，描述职责和契约。 |
| `def save(self, order: Order) -> OrderId:` | 指定方法参数及返回类型。 |
| `def save(self, order: Order) -> OrderId: ...` | 协议里的签名，保留实现位置待目标项目提供。 |
| `quantity = 2`、`quantity: int = 2` | 赋值或声明并赋值。 |
| `quantity += 1` | 修改已有变量。 |
| `store.save(order)` | 调用已声明的接口，输入和失败方式由设计约定。 |

同一绑定名有显式来源时优先用它。简写可能有多个来源时，标出歧义。两个互相冲突的显式来源需确认后再生成对应源码。

```pseudocode
引入 Protocol、AbstractContextManager
从 dataclasses 引入 dataclass
from typing import Iterable as Items
import types as runtime_types

class OrderStore(Protocol):
    def save(self, order: Order) -> OrderId: ...

class Checkout:
    def submit(self, order: Order) -> OrderId:
        quantity: int = 1
        quantity += 1
        校验 `quantity` 符合订单限制。
        return self.store.save(order)
```

## 分支、循环与异常

| 写法 | 用途 |
| --- | --- |
| `if ready:`、`elif retryable:`、`else:` | 按条件选择相应分支。 |
| `如果 条件：`、`否则：` | 用自然语言写分支标题，子语句缩进。 |
| `for item in items:` | 遍历有限集合。 |
| `while pending:` | 在条件成立时重复。设计应能说明终止条件。 |
| `break`、`continue` | 结束当前循环，或直接开始下一次迭代。 |
| `try:`、`except OutOfStock:`、`finally:` | 捕获指定异常，并在正常或异常离开时执行约定的清理。 |
| `raise OutOfStock`、`抛出 OutOfStock。` | 结束正常路径并报告错误。 |
| `return order_id`、`返回 order_id。` | 结束当前函数并返回结果。 |
| `pass`、`...` | 表示空操作或待补齐的代码位置。 |
| `match status:`、`case "paid":` | 按 Python 风格进行模式匹配。 |
| `async def load():`、`await fetch()` | 表达异步函数和显式等待。实现时按项目的异步 API 落地。 |
| `yield item` | 从生成器产生一个值。 |
| `goto invalid`、`跳到 invalid。` | 跳转到同一函数中的已声明标签。 |
| `如果请求无效，跳到 invalid。` | 根据一句自然语言的条件和标签决定跳转。 |
| `label invalid:` | 声明函数内唯一的处理段。 |

跳转可从普通分支退出到外围处理段，目标不能位于其他块内，也不能绕过后续需要的变量初始化、释放或事务边界。

```pseudocode
def parse_quantity(value):
    如果 `value is None`：
        跳到 invalid。
    否则：
        try:
            quantity = int(value)
        except ValueError:
            goto invalid
        if quantity <= 0:
            goto invalid
        return quantity

    label invalid:
        抛出 InvalidQuantity。
```

## 在一句话里夹写代码

用反引号隔开需要检查的片段，例如「把 `stock - qty` 记为 `remaining`」或「调用 `store.save(order)`」。条件标题和「验证」语句内的代码片段使用表达式，其余位置还可放一条完整的简单语句，例如 `raise OutOfStock`。多行代码写成独立的缩进块。

事务、并发、P/V、SQL 和验收用例有各自的写法与检查范围，见[语句索引](https://github.com/Mryan2005/GPT-Skill-Software-Development-Framework/wiki/Statement-Reference)。语法检查以仓库脚本为准，Python 风格的控制结构可参照 [Python 复合语句](https://docs.python.org/3/reference/compound_stmts.html)。
