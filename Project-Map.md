# 项目三维架构

在已有项目里调用 `$project-map`，Codex 会读取本地代码、核对声明与引用位置，提炼业务流程并生成可交互的网页。Framework 也识别 `/project-map`。

## 快速开始

```text
$project-map 分析当前项目，解释每个包，生成离线网页。
$project-map 给我一个能实时刷新的本地预览，同时导出快照。
$project-map 找出其他应用通过窗口或实例句柄能调用的入口，说明处理方式。
$project-map no-save 追踪保存订单经过的 API、业务步骤、表和底层包。
```

解析使用 Python 3.10 及以上和 [requirements-map.txt](https://github.com/Mryan2005/GPT-Skill-Software-Development-Framework/blob/main/plugins/software-development-framework/skills/project-map/scripts/requirements-map.txt)。运行时使用 `packaging`，Python 3.10 读取 TOML 清单还需 `tomli`。查看离线网页无需 npm、数据库或模型密钥。

默认导出到本机 Codex 状态目录，按项目根路径隔离。也可指定 HTML 输出位置。实时预览只监听本机，关闭服务后，可继续使用已导出的快照。`no-save` 只在回复中展示分析。

## 逛一栋楼

拖动旋转，滚轮缩放，右键平移。点击左侧楼层名可单独查看，再点一次恢复全部楼层。用筛选同时查看多个楼层。下方按钮可拉开楼层或恢复全景。

| 楼层 | 点开箱子能看到什么 |
| --- | --- |
| L4 界面接口 | API 的方法、路径、处理函数、参数、响应及调试表单。「接口句柄」房间列出其他应用通过句柄调用的入口，缺少接收端证据时省略该房间。 |
| L3 业务逻辑 | Codex 依据源码提炼的操作步骤、失败分支、文件和行号。 |
| L2 数据访问 | 分行的 `CREATE TABLE`、表结构来源、关联和使用位置。 |
| L1 基础设施 | 框架、自研包、第三方依赖和标准库的用途、版本依据、上下游和项目内的具体使用情况。 |

点击楼层上的房间名牌，或在右侧索引里点击房间名，可单独进入小房间。界面接口区用工位屏幕展示 API 和句柄接口，业务区把流程放在茶几上，数据区在阅览桌上展示数据表，基础设施区将包放在工作台上。房间中只显示该区的对象和内部连线。选中对象后点击“返回整栋楼”，可继续查看跨房间的关联。

点击模型里的箱子，其他箱子变成虚影，箭头指向使用的对象。红线标出有同一作用域内固定版本证据的冲突。点击空白处或按 Esc 取消选择。搜索、索引和依赖表可以直接打开详情，搜索命中处理函数时定位到对应路由。无 WebGL 时自动显示依赖表。

## 查看相关代码

选中箱子，在详情底部的「被引用」「依赖」「依据」旁点击「相关代码」。列表按文件分组，同一文件的同一行只计一次，多种用途一起显示。复制按钮会复制项目相对路径和行号，方便粘贴到编辑器。只有文件级信息时仅复制路径。

- 对 API，可分别定位路由注册和处理函数。例如 SSPUBot 的 `POST /api/spiders` 在 [第 373 行注册，第 374 行定义处理函数](https://github.com/YohooSoft/SSPUBot-Public/blob/49b5e37aac2bb4f54db65bc645be2a9e86619032/SSPUBot/SpiderNew/spider_api.py#L373-L374)。
- 对句柄接口，可核对窗口消息接收分支、库函数的导出位置和已知的获取、释放函数。
- 对业务流程和数据表，可查看步骤、建表、读写、映射、主键和外键位置。通过业务步骤间接访问表时，会标明流程名。
- 对包，可查找项目文件和实际导入位置。仅在清单中声明或通过其他包间接引入时，可查「依据」和「被引用」。这些版本记录不计作代码位置。

默认离线查看。若项目对应已核实的公开 GitHub 仓库，且当前代码与该提交一致，可在导出时用 `--github OWNER/REPO@完整提交哈希` 指定源版本。仓库名和提交号由导出者明确提供，脚本不读取 Git 远程地址。点击位置旁的外链图标会在新标签页打开固定版本的对应文件或代码行。本机实时预览始终使用本地位置。

## 追踪外部应用的句柄调用

「接口句柄」房间中的每个箱子代表一条接收的消息或一个导出的操作。搜索消息名、接收函数、句柄类型或导出函数名可打开相应详情。选中箱子后可沿连线查看有源码依据的业务步骤。

| 调用方式 | 举例 | 在详情中核对 |
| --- | --- | --- |
| 窗口消息 | 其他应用向目标窗口的 `HWND` 发送 [`WM_COPYDATA`](https://learn.microsoft.com/en-us/windows/win32/dataxchg/wm-copydata)，目标窗口在 [Qt `nativeEvent`](https://doc.qt.io/qt-6/qwidget.html#nativeEvent) 或 Win32 窗口过程中处理 | 消息标识、接收函数、文件和行号 |
| 库函数 | 调用方从 `dict_open()` 获取 `DictionaryHandle`，传给 `dict_lookup(dict, word)`，最后用 `dict_close(dict)` 释放 | 导出签名、句柄参数、返回类型及可匹配的获取和释放函数 |

窗口入口的依据是接收分支。仅调用 `winId()`、向其他窗口发消息、连接普通 Qt 信号槽或处理绘制事件，均不足以认定外部接口。库函数要有 [`Q_DECL_EXPORT`](https://doc.qt.io/qt-6/sharedlibrary.html)、[`__declspec(dllexport)`](https://learn.microsoft.com/en-us/cpp/build/exporting-from-a-dll-using-declspec-dllexport?view=msvc-170) 等导出标记和句柄参数。仅返回句柄的工厂显示在相关操作详情。内部数据库连接、游标、队列、进程和文件流不占接口位置。

这些入口由静态分析识别，实际调用方、编译开关和运行时可达性仍需单独核对。复杂宏、间接分发及动态注册可能遗漏。同类型的创建与释放函数只作核对线索。查看器不获取窗口句柄、不发消息、不加载库。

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

Python 分析覆盖可定位的静态导入和部分动态导入、常见清单、锁文件、虚拟环境的发行元数据、显式路由以及部分 Qt 和 Win32 消息接收分支。C/C++ 源文件和头文件只补充可定位的窗口消息和库导出接口。SQL 文件及 Python 字符串补充表定义和读写依据。Java 只读取显式 JPA 表和关联映射。运行时拼接的路由或表名、部署环境与数据库的实际状态需要单独核对。

默认离线分析。需要查公开的间接依赖时，指定已确认公开的包名和精确版本。只以本地或指定版本元数据支持的关系为准。清单里出现的包不一定已安装或运行。

源码变化会使相关旧解释失效。重新调用 `$project-map` 可让 Codex 核对新证据并补齐解释。单独执行扫描脚本只提取静态证据。导出的文件含项目结构、表定义和相对源码位置，分享前请检查。

[返回首页](https://github.com/Mryan2005/GPT-Skill-Software-Development-Framework/wiki/Home)
