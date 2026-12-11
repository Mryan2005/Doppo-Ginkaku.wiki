# SQL 语句手册

[返回语句手册](https://github.com/Mryan2005/GPT-Skill-Software-Development-Framework/wiki/Statement-Reference)

## 四种入口

| 写法 | 什么时候用 |
| --- | --- |
| Markdown 围栏 `sql postgres`、`sql mysql`、`sql sqlite` | 直接写指定方言的 SQL，允许多行和多条语句。 |
| Markdown 围栏 `sql-like postgres` | 用中文操作词描述 SQL，每行一条。 |
| `SQL[postgres] SELECT id FROM orders` | 在行为或验收伪代码中插入单行 SQL。 |
| `类SQL[postgres] 从 orders 查询 id` | 在行为或验收伪代码中插入单行中文类 SQL。 |

方言可省略，此时使用通用解析。已有数据库项目写明实际方言。SQL 中的 `:order_id` 等参数只是占位，执行时由项目的数据库接口绑定。

## 查询、新增、修改与删除

| 目的 | 原生 SQL | 中文类 SQL |
| --- | --- | --- |
| 查询列 | `SELECT id, quantity FROM order_items` | `从 order_items 查询 id, quantity` |
| 按条件查询 | `SELECT id FROM order_items WHERE order_id = :order_id` | `从 order_items 查询 id 条件 order_id = :order_id` |
| 新增一行 | `INSERT INTO order_items (id, order_id, quantity) VALUES (:id, :order_id, :qty)` | `向 order_items 插入 (id、order_id、quantity) 值 (:id, :order_id, :qty)` |
| 修改指定行 | `UPDATE order_items SET quantity = :qty WHERE id = :id` | `更新 order_items 设置 quantity = :qty 条件 id = :id` |
| 修改整表 | `UPDATE order_items SET quantity = 1` | `更新 order_items 设置 quantity = 1` |
| 删除指定行 | `DELETE FROM order_items WHERE id = :id` | `删除 order_items 条件 id = :id` |
| 删除整表的行 | `DELETE FROM order_items` | `删除 order_items 全部` |

修改未写条件时作用范围为整张表。中文删除要求明确写出 `条件` 或 `全部`。评审时应核对范围、受影响的记录和回滚验证。

## 建表、索引与外键

- `建表 order_items (...)` 对应 `CREATE TABLE order_items (...)`。字段名、类型、默认值和表约束在括号内按 SQL 写。
- `为 order_items 添加外键 (order_id) 引用 orders (id)` 对应 `ALTER TABLE order_items ADD FOREIGN KEY (order_id) REFERENCES orders (id)`。支持在两个括号里列出多列，列的顺序应和目标键一致。
- 使用 `PRIMARY KEY` 表示行标识，`NOT NULL` 声明必填，`UNIQUE` 声明唯一，`CHECK (...)` 声明值约束。用 `CREATE INDEX ... ON ...` 表达索引设计。
- 关联、聚合与更复杂的结构变更直接使用原生 SQL。常见写法包括 `JOIN ... ON ...`、`GROUP BY`、`HAVING`、`ORDER BY`、`LIMIT` 和 `ALTER TABLE`。具体子句按实际方言选择。

```sql postgres
CREATE TABLE orders (
    id BIGINT PRIMARY KEY
);

CREATE TABLE order_items (
    id BIGINT PRIMARY KEY,
    order_id BIGINT NOT NULL,
    quantity INTEGER NOT NULL CHECK (quantity > 0),
    FOREIGN KEY (order_id) REFERENCES orders (id)
        ON DELETE CASCADE ON UPDATE RESTRICT
);

CREATE INDEX idx_order_items_order_id ON order_items (order_id);

SELECT o.id, SUM(i.quantity) AS total_quantity
FROM orders AS o
JOIN order_items AS i ON i.order_id = o.id
GROUP BY o.id
HAVING SUM(i.quantity) > 0
ORDER BY o.id
LIMIT 20;
```

## 删除与更新级联

中文外键写法可以分别写 `删除时` 和 `更新时`，每种动作最多写一次。省略时按数据库的默认行为。SQLite 的外键在 `建表` 或原生 `CREATE TABLE` 的约束中声明，已有表的变更按项目的重建迁移处理。

| 中文动作 | SQL | 父记录变化时如何处理引用 |
| --- | --- | --- |
| `级联` | `CASCADE` | 删除子记录，或把引用改为新的父键。 |
| `限制` | `RESTRICT` | 有引用阻碍操作时拒绝变更。 |
| `置空` | `SET NULL` | 将引用列置为 NULL，列必须允许该值。 |
| `设为默认` | `SET DEFAULT` | 将引用列设置为默认值，结果仍须满足约束。 |
| `不执行动作` | `NO ACTION` | 保留引用，按数据库的约束检查时机判断操作能否完成。 |

```sql-like postgres
建表 order_items (id BIGINT PRIMARY KEY, order_id BIGINT NOT NULL, quantity INTEGER NOT NULL)
为 order_items 添加外键 (order_id) 引用 orders (id) 删除时 级联 更新时 限制
向 order_items 插入 (id、order_id、quantity) 值 (:id, :order_id, :qty)
从 order_items 查询 id, quantity 条件 order_id = :order_id
更新 order_items 设置 quantity = :qty 条件 id = :id
删除 order_items 条件 id = :id
```

## 在事务和验收中使用

```pseudocode
def remove_order(order_id):
    with store.transaction() as tx:
        SQL[postgres] DELETE FROM orders WHERE id = :order_id
        返回受影响的订单行数。

test deletes_only_child_rows_of_selected_order:
    准备：
        在隔离测试库中分别保存订单 1、订单 2 及其明细。
    执行：
        以 order_id=1 调用 remove_order。
    验证：
        类SQL[postgres] 从 order_items 查询 order_id 条件 order_id = 1
        验证结果为空，且订单 2 的明细仍然存在。
```

保存前的检查负责解析 SQL。目标表结构、约束生效、迁移权限、实际级联影响和回滚分别用项目证据验证。独立 SQL 稿可用 `review_design_syntax.py --format sql --dialect postgres -` 审查。[Framework 的 SQL 检查](https://github.com/Mryan2005/GPT-Skill-Software-Development-Framework/blob/main/plugins/software-development-framework/skills/software-development-framework/references/design-sql.md) · [PostgreSQL SQL 命令](https://www.postgresql.org/docs/current/sql-commands.html) · [SQLite 外键动作](https://www.sqlite.org/foreignkeys.html)
