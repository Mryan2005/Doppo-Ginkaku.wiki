# 设计语言与验收

逐条语法和用例见[语句手册](https://github.com/Mryan2005/GPT-Skill-Software-Development-Framework/wiki/Statement-Reference)。
详细设计按可验收的变更划分小节。每节写清需求、改动位置、行为、目标语言源码骨架和验收案例。生成代码时优先复用项目已有的类型、接口和组件。

## 行为伪代码

`pseudocode` 围栏采用 Python 式缩进。可以写 `class`、`def`、类型、分支和异常，也可以用自然语言表达动作。句子中的代码用反引号标出，保存前可独立检查这些片段。

```pseudocode
引入 Protocol
从 dataclasses 引入 dataclass
from typing import Iterable as Items

def reserve(stock, qty):
    如果 `stock < qty` 嘅話：
        就 `raise OutOfStock`。
    返回 `stock - qty`。
```

简写引入必须能在目标环境中唯一解析。同名时可以指定来源。用 `goto invalid` 或「跳到 invalid」进入同一函数的共用处理段，用 `label invalid:` 声明目标。跳转不能进入其他块、跨过后续仍需使用的变量初始化，或跨越事务和并发块。

`with ...transaction() as tx:` 定义提交与回滚边界。`with parallel() as group:` 定义独立只读任务和汇合点。生成源码时要保持设计中的失败与状态变更语义。[行为语法与源码骨架](https://github.com/Mryan2005/GPT-Skill-Software-Development-Framework/blob/main/plugins/software-development-framework/skills/software-development-framework/references/design-pseudocode.md)

## 低代码界面

在 `ui` 围栏里混用中文和 HTML。结构用标签表达，相对和绝对定位按 CSS 映射。绝对定位需要在同一片段中有明确的参照容器。

```ui
<区域 布局="相对">
    <表单 在相对 x为1px，y为1px 提交时调用 filter_orders，传输到 /orders，提交方式 get 绑定样式 order-form>
        <标签 对应控件="query">订单编号</标签>
        <输入框 标识="query" 名称="query" 类型="搜索">
        <按钮 类型="提交">筛选</按钮>
    </表单>
    <文本 布局="绝对" 顶部="8px" 右侧="8px" role="status">0 条</文本>
</区域>
```

`关联的函数` 引用行为伪代码，`传输到的位置` 对应表单 `action`。空引号可作为中文草案占位。事件绑定、是否阻止表单默认提交、校验和失败处理按行为伪代码落地至项目的 JavaScript 或组件代码。[界面语句、布局与事件](https://github.com/Mryan2005/GPT-Skill-Software-Development-Framework/blob/main/plugins/software-development-framework/skills/software-development-framework/references/design-ui.md)

## SQL 与中文类 SQL

可以使用 `sql postgres` 等原生 SQL 围栏，或用 `sql-like postgres` 写中文操作。表名、列、条件和绑定参数仍采用目标数据库的语法。

```sql-like postgres
建表 order_items (id BIGINT PRIMARY KEY, order_id BIGINT NOT NULL, quantity INTEGER NOT NULL)
为 order_items 添加外键 (order_id) 引用 orders (id) 删除时 级联 更新时 限制
向 order_items 插入 (id、order_id、quantity) 值 (:item_id, :order_id, :quantity)
从 order_items 查询 id, quantity 条件 order_id = :order_id
更新 order_items 设置 quantity = :quantity 条件 id = :item_id
删除 order_items 条件 id = :item_id
```

亦可在行为伪代码中单行使用 `SQL[postgres] ...` 或 `类SQL[postgres] ...`。保存前解析语句，数据库的实际约束、级联范围和迁移结果在隔离测试中验证。[SQL 方言与检查规则](https://github.com/Mryan2005/GPT-Skill-Software-Development-Framework/blob/main/plugins/software-development-framework/skills/software-development-framework/references/design-sql.md)

## 信号量互斥与验收

同一资源的访问者共享初始许可数为 1 的信号量。用 `P(sem)` 或 `wait(sem)` 取得许可，用 `V(sem)` 或 `signal(sem)` 释放。也可以直接写「等待信号量 sem」与「释放信号量 sem」。

```pseudocode
def update_shared_state(sem):
    P(sem)
    try:
        更新共享状态。
    finally:
        V(sem)

test exception_releases_permit:
    准备：
        用同一个信号量启动两个工作线程，让首个线程进入临界区后抛出 RuntimeError。
    执行：
        记录首个线程的异常，再等待第二个线程进入临界区。
    验证：
        验证原异常为 RuntimeError，第二个线程能在测试超时前进入。
```

`test` 用例按准备、执行、验证编排。准备可省略，执行和验证必填，验证至少有一条断言。开发阶段以同一用例标识映射到项目测试，记录真实运行结果。[信号量与并发验收](https://github.com/Mryan2005/GPT-Skill-Software-Development-Framework/blob/main/plugins/software-development-framework/skills/software-development-framework/references/design-semaphore.md) · [测试语法与源码映射](https://github.com/Mryan2005/GPT-Skill-Software-Development-Framework/blob/main/plugins/software-development-framework/skills/software-development-framework/references/design-acceptance.md)

## 文本 UML

用类风格声明参与者、系统和用例。模型使用 Markdown 的纯文本 `uml` 围栏保存。[UML 语句和示例](UML-Statements)
