# 三级自动开发

启用 Software Development Framework 后，直接告诉 Codex 需要改什么。它会用一句话说明本次模式和选择依据，无需先填写风险表。也可以显式调用 `$software-development-framework` 加上自然语言任务。`/dev` 写在对 Skill 的请求中。

## 自动选择

Framework 先定位实际入口和相关调用方，判断影响能否限制在局部、出错会改变什么、涉及多少相互依赖的模块。项目规模和改动行数都不能单独决定模式。

| 你的请求 | 选用模式 | 决定因素 |
| --- | --- | --- |
| 把支付页的「确人」改成「确认」 | Quick | 只改显示文字，提交和扣款行为不变。 |
| 词典已有收藏服务，给详情页加上收藏和取消收藏，失败时保留原状态 | Standard | 涉及界面与服务协作，需要明确两种操作及失败结果。 |
| 修复一行并发回调重复扣款的代码 | Rigorous | 核心业务和并发风险，一行也可能产生重复副作用。 |

影响尚不清晰时先按 Standard 定位。发现涉及数据库读写、迁移、权限、核心规则、并发或高耦合的大规模重构时，自动升到 Rigorous，先补齐缺少的步骤。比如词典收藏从复用现有接口扩大到新增表和迁移数据，应在动数据库之前完成设计和审查。

## 手动指定

```text
/dev quick 修复按钮文字
/dev standard 增加词典收藏功能
/dev rigorous 重构整个订单支付系统
```

也可以说「这次请用严格模式」。选择仅随当前任务延续。手动模式不会自行切换，风险超出该档时会明确提示并针对风险做验证。项目已有的审批、交接和必检规则仍然有效。帮助文档中引用的命令不会触发开发。

## 各模式会做什么

- **Quick** 定位、最小修改、针对性验证。只加载当前任务相关内容，默认跳过需求建档、详细设计与设计审查。由另一会话复核目标行为。
- **Standard** 对齐需求，用简要设计明确入口、复用位置、失败行为和验收条件，开发后由需求审查员核对原句和实际差异，再由独立验收者自行查证和复测。已有详细设计沿用通过审查的修订和交接包。
- **Rigorous** 设计代理交付完整设计、伪代码、源码骨架和验收。语法与逻辑分别审查。独立测试作者依据公开契约准备额外用例，开发代理只拿到公开交接内容。开发后运行公开和隐藏测试，由需求和源码评审员分别检查。验收者另开会话复测。

详见[大型项目开发](https://github.com/Mryan2005/GPT-Skill-Software-Development-Framework/wiki/Large-Project-Workflow)。各档的开发者都不能作出最终验收结论。缺少独立会话时，分开说明自测结果与未完成的验收。

## 怎样核对结果

- Quick 的针对性检查应能检出原问题。缺少可执行条件时说明未验证项。
- Standard 的验收员不继承开发者的对话、记忆和答案。仅构建成功不能代替行为验收。
- Rigorous 在单独的测试环境执行开发者事先看不到的用例。交接包、测试清单或实现变化后，旧结果不能继续用于交付。测试失败、漏跑、跳过或无法隔离时列出缺口。
- `/wish` 只要求初稿，`/design` 只要求设计，`no-save` 保持只读。任何档位都不额外授权发布或部署。

实现细节见[常规流程](https://github.com/Mryan2005/GPT-Skill-Software-Development-Framework/blob/main/plugins/software-development-framework/skills/software-development-framework/references/delivery.md)和[严格流程与隐藏测试](https://github.com/Mryan2005/GPT-Skill-Software-Development-Framework/blob/main/plugins/software-development-framework/skills/software-development-framework/references/rigorous.md)。
