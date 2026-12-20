# 使用示例

逐条语法和用例见[语句手册](https://github.com/Mryan2005/GPT-Skill-Software-Development-Framework/wiki/Statement-Reference)。
## 常用命令

在目标项目中打开 Codex，按需要调用下列命令。带 `no-save` 的设计在回复中展示草案。

| 示例 | 结果 |
| --- | --- |
| `$software-development-framework /wish no-save 我希望报表能按时区筛选` | 以只读方式澄清场景与验收，需求足够明确时在回复中给出伪代码和源码骨架草案。 |
| `$software-development-framework /wish no-save 我想在订单列表加个筛选栏` | 用 HTML 风格的低代码语句起草界面，标明控件、布局及已确认的操作。 |
| `$software-development-framework /design no-save 细化订单提交的事务与错误路径` | 在回复中展示设计伪代码、目标语言源码骨架和验收案例。 |
| `$software-development-framework /design review 检查报表接口方案` | 核对接口、兼容性及验证路径。 |
| `$software-development-framework /design 细化订单筛选界面和提交行为` | 给出界面语句、相对或绝对布局、事件引用和交互验收。 |
| `/dev quick 修复按钮文字` | 修改后核对目标按钮的实际文案。 |
| `/dev standard 增加词典收藏功能` | 明确使用场景和验收条件，设计并实现，再做独立验收。 |
| `/dev rigorous 重构整个订单支付系统` | 完整设计、多代理审查、开发、隐藏测试和独立验收。 |
| `$software-development-framework /dev 实现并验证已确认的时区筛选需求` | 在指定范围内完成开发和验收。 |
| `$software-development-framework /resume` | 核对当前进度、证据和续接位置。 |
| `$software-development-framework /release v1.2.0` | 按项目的发布流程处理指定版本并验证结果。 |

## 示例：订单列表筛选

先用 `/wish no-save` 澄清使用者、要筛选的字段和结果。进入 `/design` 时，将界面、行为与验收写在同一个设计小节。

```ui
<表单 在相对 x为1px，y为1px 提交时调用 filter_orders，传输到 /orders 绑定样式 order-form>
    <标签 对应控件="order-query">订单编号</标签>
    <输入框 标识="order-query" 名称="query" 类型="搜索">
    <按钮 类型="提交">筛选</按钮>
</表单>
```

```pseudocode
def filter_orders(event):
    调用 `event.preventDefault()`，保留当前页面。
    从表单读取 `query`，去掉首尾空白。
    筛选已加载的订单，同步更新结果列表和计数。

test filter_orders_matches_requested_id:
    准备：
        列表中有两笔订单，编号分别为 A01 和 A02。
    执行：
        输入 A01 后按回车，触发 `filter_orders`。
    验证：
        验证列表只显示 A01，且地址不变。
        验证结果计数为 1 条。
```

界面里的函数名对应行为伪代码。源代码和测试映射到项目实际的组件和测试框架。设计保存前先过独立审查，行为通过与否以实际测试结果为准。[设计语言与验收](https://github.com/Mryan2005/GPT-Skill-Software-Development-Framework/wiki/Design-Language)

## 示例：给项目 Agent 加规则

> `$agent-rules` 给所有项目 Agent 加一条规则，修改 API 路由后必须运行 API 测试并记录结果。

Skill 会把已确认的项目约定写到实际生效的规则文件，并指出适用范围。目录或角色专属约定可交给相应配置。[独立审查与 Agent 规则](https://github.com/Mryan2005/GPT-Skill-Software-Development-Framework/wiki/Review-and-Agent-Rules)
