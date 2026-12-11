# 界面语句手册

[返回语句手册](https://github.com/Mryan2005/GPT-Skill-Software-Development-Framework/wiki/Statement-Reference)

在 `ui` 围栏中混用原生 HTML 与中文标签。界面语句描述结构、布局和事件入口，业务行为写在对应的伪代码函数里。

## 推荐写法：位置、动作、样式

```ui
<表单 在相对 x为1px，y为1px 提交时调用 filter_orders，传输到 /orders，提交方式 get 绑定样式 order-form compact>
    <标签 对应控件="query">订单编号</标签>
    <输入框 标识="query" 名称="q" 类型="搜索">
    <按钮 类型="提交" 绑定样式 primary>筛选</按钮>
</表单>
```

| 段 | 用法 |
| --- | --- |
| 位置 | 写 `在正常流`、`在相对`、`在绝对`，或提供坐标，如 `在相对 x为1px，y为1px`。坐标分别对应 CSS 的 `left`、`top`。 |
| 动作 | 用中文逗号分隔，例如 `提交时调用 filter_orders，传输到 /orders，提交方式 get`。事件写函数名，表单地址和方式对应 `action`、`method`。 |
| 样式 | 写 `绑定样式` 后接项目中的 CSS 类名。用空格分隔多个类。例如 `绑定样式 order-form compact` 对应 `class="order-form compact"`。 |

直接写要填写的内容，暂未指定的项可省略。混用 HTML 属性或中文属性时，推荐将它们写在自然语言描述前。例如 `<按钮 类型="按钮" 点击时调用 reset_filters 绑定样式 secondary>`。

## 元素

| 元素 | 中文标签 | 使用方式 |
| --- | --- | --- |
| `main`、`section`、`div` | 页面、区域、容器 | 分别包裹页面主内容、主题区域或通用容器。 |
| `header`、`nav`、`footer` | 使用原标签 | 包裹页眉、导航和页尾。 |
| `article`、`aside` | 使用原标签 | 包裹独立内容或补充内容。 |
| `h1`、`h2`、`h3` | 使用原标签 | 表达标题层级。 |
| `p`、`span`、`strong` | 文本对应 `p` | 分别表示段落、行内片段与强调。 |
| `br`、`hr` | 使用原标签 | 分别用于换行和主题分隔，无需闭合标签。 |
| `a`、`img` | 使用原标签 | 分别表示链接与图片，常用 `href` 与 `src`、`alt`。 |
| `form`、`fieldset`、`legend` | 表单对应 `form` | 分别包裹表单、控件组和组标题。 |
| `label`、`input`、`button` | 标签、输入框、按钮 | 给控件命名、输入值或触发交互。`input` 无需闭合标签。 |
| `select`、`option`、`textarea` | 使用原标签 | 分别表示下拉框、选项和多行输入。 |
| `ul`、`ol`、`li` | 列表对应 `ul`，列表项对应 `li` | 包裹无序或有序列表，用 `li` 表示单项。 |
| `table`、`thead`、`tbody`、`tr`、`th`、`td` | 使用原标签 | 分别表示表、表头区、表体区、行、表头单元格、数据单元格。 |

## 属性与布局

| 中文写法 | 原生属性或对应含义 |
| --- | --- |
| `标识="query"` | `id="query"`，同一片段内唯一。 |
| `类名="filter"` | `class="filter"`，引用目标项目样式。 |
| `名称="q"` | `name="q"`，提交或取值时使用的字段名。 |
| `类型="搜索"` | `type="search"`。可用 `文本`、`提交`、`按钮` 分别映射到 `text`、`submit`、`button`。 |
| `对应控件="query"` | `for="query"`，将标签关联到控件 ID。 |
| `传输到的位置="/orders"` | 表单的 `action="/orders"`。 |
| `提交方式="get"` | 表单的 `method`。支持 `get`、`post`、`dialog`，按目标项目的表单行为选用。 |
| `布局="正常流"` | `data-layout="flow"`，也是默认布局。 |
| `布局="相对"` | `data-layout="relative"`，保留文档流中的原位置。 |
| `布局="绝对"` | `data-layout="absolute"`，以同一片段内的已定位祖先为参照。 |
| `顶部="1px"`、`右侧="1px"`、`底部="1px"`、`左侧="1px"` | `data-top`、`data-right`、`data-bottom`、`data-left`。用于相对或绝对定位。 |
| `位于相对x为1px，相对y为1px地方` | 把 `x` 映射为 `left`，把 `y` 映射为 `top`。要用绝对定位，两处都写 `绝对`。 |
| `排列="横向"`、`排列="纵向"` | `data-stack="row"`、`data-stack="column"`，对应 Flex 排列方向。 |
| `间距="8px"` | `data-gap="8px"`，与 `data-stack` 一起使用。 |

偏移支持纯零以及 `px`、`em`、`rem`、`%`、`vw`、`vh`、`ch`；偏移可为负数，间距使用非负值。一条定位短句已经设置布局、左偏移和上偏移，因此不要为同一属性重复声明。

## 事件引用

| 属性 | 触发时机 |
| --- | --- |
| `关联的函数="filter_orders"` | 用在表单时绑定提交，用在按钮时绑定点击。 |
| `data-on-submit="filter_orders"` | 提交表单。 |
| `data-on-click="reset_filters"` | 点击控件。 |
| `data-on-input="update_query"` | 控件值随输入变化。 |
| `data-on-change="select_status"` | 控件值改变并触发 change。 |
| `data-on-keydown="navigate_results"` | 按键按下。 |
| `data-on-focus="show_hint"` | 获得焦点。 |
| `data-on-blur="hide_hint"` | 失去焦点。 |

动作对应的短句为 `提交时调用`、`点击时调用`、`输入时调用`、`改变时调用`、`按键时调用`、`聚焦时调用` 和 `失焦时调用`。属性值使用函数名或方法名，例如 `Orders.filter`。草案中尚未确定的动作可以暂时省略。生成可运行原型前补齐配置，或保持提交操作未启用。业务动作、是否阻止默认提交、错误处理和界面状态更新由行为伪代码描述。

```ui
<页面 布局="相对" 排列="纵向" 间距="8px">
    <表单 提交时调用 filter_orders，传输到 /orders，提交方式 get 绑定样式 order-form>
        <标签 对应控件="query">订单编号</标签>
        <输入框 标识="query" 名称="query" 类型="搜索" data-on-input="update_query">
        <按钮 类型="提交">筛选</按钮>
    </表单>
    <文本 位于绝对x为1px，绝对y为1px地方 role="status">0 条</文本>
</页面>
```

保存检查覆盖当前标签集合、闭合、重复 ID、定位参照与事件引用格式。实际视觉效果、键盘顺序和事件绑定通过目标界面验收。[Framework 界面规范](https://github.com/Mryan2005/GPT-Skill-Software-Development-Framework/blob/main/plugins/software-development-framework/skills/software-development-framework/references/design-ui.md) · [HTML 元素表](https://html.spec.whatwg.org/multipage/indices.html#elements-3) · [CSS 定位](https://www.w3.org/TR/css-position-3/)
