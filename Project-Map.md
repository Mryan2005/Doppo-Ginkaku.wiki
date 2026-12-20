# 项目三维架构

在已有项目里调用 `$project-map`，Codex 会读取本地代码、核对声明与引用位置，提炼业务流程并生成可交互的网页。Framework 也识别 `/project-map`。

## 快速开始

```text
$project-map 分析当前项目，解释每个包，生成离线网页。
$project-map 给我一个能实时刷新的本地预览，同时导出快照。
$project-map no-save 追踪保存订单经过的 API、业务步骤、表和底层包。
```

解析使用 Python 3.10 及以上和 [requirements-map.txt](https://github.com/Mryan2005/GPT-Skill-Software-Development-Framework/blob/main/plugins/software-development-framework/skills/project-map/scripts/requirements-map.txt)。运行时使用 `packaging`，Python 3.10 读取 TOML 清单还需 `tomli`。查看离线网页无需 npm、数据库或模型密钥。

默认导出到本机 Codex 状态目录，按项目根路径隔离。也可指定 HTML 输出位置。实时预览只监听本机，关闭服务后，可继续使用已导出的快照。`no-save` 只在回复中展示分析。

## 逛一栋楼

拖动旋转，滚轮缩放，右键平移。点击左侧楼层名可单独查看，再点一次恢复全部楼层。用筛选同时查看多个楼层。下方按钮可拉开楼层或恢复全景。

| 楼层 | 点开箱子能看到什么 |
| --- | --- |
| L4 界面接口 | API 的方法、路径、处理函数、参数、响应及调试表单。另一个房间列出连接、窗口、文件等资源句柄及获得位置。 |
| L3 业务逻辑 | Codex 依据源码提炼的操作步骤、失败分支、文件和行号。 |
| L2 数据访问 | 分行的 `CREATE TABLE`、表结构来源、关联和使用位置。 |
| L1 基础设施 | 框架、自研包、第三方依赖和标准库的用途、版本依据、上下游和项目内的具体使用情况。 |

点击楼层上的房间名牌，或在右侧索引里点击房间名，可单独进入小房间。界面接口区用工位屏幕展示 API 和句柄，业务区把流程放在茶几上，数据区在阅览桌上展示数据表，基础设施区将包放在工作台上。房间中只显示该区的对象和内部连线。选中对象后点击“返回整栋楼”，可继续查看跨房间的关联。

点击模型里的箱子，其他箱子变成虚影，箭头指向使用的对象。红线标出有同一作用域内固定版本证据的冲突。点击空白处或按 Esc 取消选择。搜索、索引和依赖表可以直接打开详情，搜索命中处理函数时定位到对应路由。无 WebGL 时自动显示依赖表。

## 查看表结构

详情顶部的“复制 SQL”会保留缩进和换行。字段、复合主键、外键、引用目标和级联动作分行展示。例如，下面是排版示意。

```sql
CREATE TABLE order_items (
  order_id BIGINT NOT NULL,
  line_no INTEGER NOT NULL,
  amount DECIMAL(10, 2),
  PRIMARY KEY (order_id, line_no),
  FOREIGN KEY (order_id)
    REFERENCES orders(id)
    ON DELETE CASCADE
);
```

源码中的建表语句优先，字符串字面量会隐藏。只有 ORM 或 JPA 映射时，详情会明确标注推导来源。仅找到查询或写入时，用注释指出缺失的字段或类型。不要直接把推导结果用于数据库迁移。分析过程不连接数据库，不读取表内记录。

## 调试 API

以 [SSPUBot 的路由定义](https://github.com/YohooSoft/SSPUBot-Public/blob/49b5e37aac2bb4f54db65bc645be2a9e86619032/SSPUBot/SpiderNew/spider_api.py#L373-L411) 为例，选择 `POST /api/spiders` 后，介绍页显示 `create_spider()`。切换到 GET 会看到同一路径的读取逻辑。

展开“API 调试”，填写自己的测试服务地址、路径参数、查询字符串、JSON 格式的请求头和请求体。检查方法和目标，点击发送后查看状态、耗时、可读响应头及正文。写操作可能改变数据。调试请求从浏览器发出，受跨域策略限制。浏览器没有读到响应时，请先核对服务日志再决定是否重试。

请求不附带浏览器登录凭据，不自动跟随重定向。页面不会把填写的参数、请求头或响应写入快照。离线 HTML 可以离线阅读，主动请求接口时需要能访问该服务。

## 结果边界

Python 分析覆盖可定位的静态导入和部分动态导入、常见清单、锁文件、虚拟环境的发行元数据、显式路由和资源创建位置。SQL 文件及 Python 字符串补充表定义和读写依据。Java 只读取显式 JPA 表和关联映射。运行时拼接的路由或表名、部署环境与数据库的实际状态需要单独核对。

默认离线分析。需要查公开的间接依赖时，指定已确认公开的包名和精确版本。只以本地或指定版本元数据支持的关系为准。清单里出现的包不一定已安装或运行。

源码变化会使相关旧解释失效。重新调用 `$project-map` 可让 Codex 核对新证据并补齐解释。单独执行扫描脚本只提取静态证据。导出的文件含项目结构、表定义和相对源码位置，分享前请检查。

[返回首页](https://github.com/Mryan2005/GPT-Skill-Software-Development-Framework/wiki/Home)
