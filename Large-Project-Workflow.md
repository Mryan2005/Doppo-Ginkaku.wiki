# 大型项目开发

目标是让 Codex 读更少的无关内容，同时完整保留需求、复用已有实现、减少回归。最直接的检查方法，是挑一条需求，沿着原句、设计、实现、测试和最终行为走一遍。

## 给已有词典增加收藏

以下请求按阶段使用。前两次只做需求和设计，确认后再发开发请求。

```text
/wish 让用户可以收藏词条。保存失败时，按钮和刷新后的列表都要保持原样。
/design 请先查项目里已有的收藏、登录、表和 API，再给出可复用的设计与验收。
/dev 按已确认的词典收藏设计开发。保留搜索结果和查询历史的原有行为。
/verify 独立检查保存失败、重复点击、切换账号，以及搜索和查询历史的回归。
```

| 阶段 | 项目地图要回答的问题 | 交给下一步的内容 |
| --- | --- | --- |
| `/wish` | 现有功能是否已经覆盖部分愿望？同一条需求是否有重复、否定或修订？ | 原句、来源、确认状态、未决项和已有行为的位置。相似提示交给人核对。 |
| `/design` | 哪里取当前用户？谁在读写相关表？是否已经有可复用的业务类和接口？ | 需求 ID、源码位置、复用取舍、失败路径、伪代码、目标语言骨架和公开验收条件。 |
| `/dev` | 设计后调用方或表结构有无变化？最小改动会影响哪些入口？ | 本轮实现位置、实际差异、公开测试结果及质量变化。 |
| `/verify` | 能否找到公开测试没有覆盖的反例？旧调用方有没有受到影响？ | 每条要求的修订、实现位置、输入、预期、真实结果、回归范围和漏测项。 |

例如，程序可能在保存失败后恢复了按钮，却仍在刷新时从缓存取出错误的收藏。验收者应分别观察这两个结果。若「切换账号」此前未列入需求，先作为隔离风险核查，不得擅自扩写获批范围。

## 少读哪些内容

- 在自然语言任务中给出业务词或项目名词即可。比如收藏在源码里可能叫 `bookmark`。按阶段只取几条候选，沿实际调用点继续读。保留完整的原始需求和例外，缩短的是无关源码与重复背景。
- 允许保存时，`context --index` 将解析后的 Python 与 SQL 事实保存在项目外，按根目录隔离。按内容检查新增、修改和删除，更新受影响的引用。`index.parsed` 和 `index.reused` 可看解析与复用数。仍要读取文件指纹并核对全局关系。这些计数无法换算成 Token 收益。
- 路径、符号和表结构也可能敏感。`no-save` 与独立审查、验收均不使用持久索引。验收者从当前项目重建依据，沿反向导入和表访问找测试。遇到共享夹具、动态依赖或删除，范围可能扩大到全部 Python 测试。
- 动态注册、跨语言入口和外部消费者需要手查。索引无结果时继续核对源码、配置和项目测试。更多参数见[按阶段检索和回归计划](https://github.com/Mryan2005/GPT-Skill-Software-Development-Framework/blob/main/plugins/software-development-framework/skills/software-development-framework/references/project-context.md)。

### SSPUBot 的一次索引复测

使用本地安装的 0.8.0 和 [SSPUBot-Public 的固定提交](https://github.com/YohooSoft/SSPUBot-Public/tree/49b5e37aac2bb4f54db65bc645be2a9e86619032)。只复制 Git 跟踪的文件，在副本中执行静态分析。下面的 `MAP` 是项目地图 Skill 目录，`ROOT` 是副本根目录。

```sh
python3 -B "$MAP/scripts/project_map.py" --project "$ROOT" context --stage dev --index --task "增加用户采集通知" --term spider --limit 6
```

首次解析 41 个 Python 文件。重复检索时复用全部 41 个。在同一副本按下表顺序逐次给文件开头添加一个空行并还原修改时间，每次只改一个文件。每次另用 `--no-save` 替换 `--index` 从头计算，去掉索引统计后核对完整检索结果。

| 修改位置（相对 `SSPUBot/SpiderNew/SpiderNew/`） | 重新解析 | 复用 | 与从头计算一致 |
| --- | ---: | ---: | --- |
| `MSSQLPackage/MSSQLCore.py` | 7 | 34 | 是 |
| `Ai/AiCore.py` | 11 | 30 | 是 |
| `dataStructureSTL/Page.py` | 1 | 40 | 是 |

原始副本的 `scan` 全图输出为 164,595 字节，首次定向查询输出为 2,938 字节，含 6 条候选。两个命令返回的内容范围不同。这里只核对静态检索与解析开销，完整任务的成本和正确性需另做盲测。

## 谁负责作出结论

协调者安排交接。需求代理保留原句和修订，架构代理查调用链和复用，设计代理准备伪代码与骨架。开发代理按确认范围改实现，不能更改验收标准。测试代理由需求独立设计反例，审查代理核对逻辑和技术债，最终验收者亲自读代码、运行程序并检查行为。

按[三级开发模式](https://github.com/Mryan2005/GPT-Skill-Software-Development-Framework/wiki/Development-Modes)合并低风险职责。开发与最终验收始终分开。Rigorous 在开发前固定隐藏测试。审查、测试和验收不接收开发对话、历史经验或自测结论。宿主负责提供隔离会话，脚本检查角色分组和回执身份，不能证明宿主已经实现隔离。详见[角色分工](https://github.com/Mryan2005/GPT-Skill-Software-Development-Framework/blob/main/plugins/software-development-framework/skills/software-development-framework/references/engineering-team.md)。

## 每次交付后看什么

比较本次修改前后的重复行、循环依赖组、长函数与复杂函数，查看重复查询、过度转发、跨层调用和超出预期范围的文件。用需求 ID 和真实调用位置说明新增规则与复用。指标异常时先判断对用户、调用方和可读性的影响，重构范围仍以本次需求为准。

[质量对照](https://github.com/Mryan2005/GPT-Skill-Software-Development-Framework/blob/main/plugins/software-development-framework/skills/software-development-framework/references/quality.md)目前自动量化 Python 生产代码。基线缺失或覆盖不足时列出缺口。其他技术栈采用项目已有工具和实际差异。Quick 纯文案可以只报告改动和复核结果。

[项目经验](https://github.com/Mryan2005/GPT-Skill-Software-Development-Framework/wiki/Development-Experience)由协调者或设计者按需选择。保留来源、适用范围与可复核的实际结果，失效记录停止参与选择。评测期间各组不读写经验。

## 版本与验证目标

0.8.0 在已有三级模式、项目经验和合并检查上，增加按任务增量检索、质量对照、独立复跑和四组评测。后续建议在 0.9 阶段验证 CI 与 PR 交付的稳定性，在 1.0 前完成真实大型项目的多轮[盲测](https://github.com/Mryan2005/GPT-Skill-Software-Development-Framework/wiki/Verification-and-Evaluation)。预先确定质量相当的判据，再检验能否减少 20% 的完整任务 Token。
