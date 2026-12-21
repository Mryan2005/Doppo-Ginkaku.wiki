# Framework Approvals

在 GitHub PR 的 **Checks → Framework Approvals / Merge Gate** 查看当前提交能否合并。用户看到的外框和按钮位置由 GitHub 控制。插件负责本地命令，独立 App 负责出具检查，GitHub Rulesets 负责强制执行。[部署步骤与权限](https://github.com/Mryan2005/GPT-Skill-Software-Development-Framework/blob/main/tools/framework-approvals/README.md)

## 两种模式

每个项目在目标分支的 `.github/framework/approvals.yml` 中选择 `mode: personal` 或 `mode: team`。一份 PR 有多类修改时取要求最高的一类。

| 变更 | 个人项目 | 团队项目 |
| --- | --- | --- |
| 文档、可识别的纯注释 | 自动检查 | 自动检查 |
| 普通功能 | 独立 AI 审查 | 1 人批准 |
| 公共接口 | 独立 AI 审查及本人确认 | 1 人批准 |
| 数据库迁移、权限认证、核心架构 | 独立 AI 审查及本人确认 | 2 人批准 |
| 审批规则本身 | 本人确认 | 2 人批准 |
| 必要检查失败、超时或无法核验 | 禁止合并 | 禁止合并 |

上述批准人数是人工部分。两种模式都要通过适用的必要检查。团队模式同一人只计一票，默认排除作者、机器人、没有写权限的人以及旧提交的批准。评审人最新的批准、撤回或要求修改决定其票数，普通评论不会覆盖决定。

个人模式中，[GitHub 不允许作者批准自己的 PR](https://docs.github.com/en/pull-requests/how-tos/review-pull-requests/approving-a-pull-request-with-required-reviews)。当必要检查通过但需要本人确认时，打开检查详情点击 **确认此版本**。App 记录 PR、目标分支和版本、提交、检查 ID、账号及时间。它不会代替 GitHub 原生批准。作者默认还需要写权限。新提交、改投目标分支或重审都要重新确认。

## 看懂检查结果

以下为团队模式的示例数据。

**🔴 禁止合并 · 2 个阻塞项**

| 检查项目 | 结果 | 说明 |
| --- | --- | --- |
| 需求完成度 | ❌ | 7/8，R008 刷新后未保留收藏 |
| 设计一致性 | ✅ | 符合批准的接口设计 |
| 源码审查 | ✅ | 未发现阻塞问题 |
| 自动化测试 | ❌ | 41/42，查看对应 Actions 运行 |
| 架构检查 | ✅ | 没有新增 Python 循环依赖 |
| 代码复用 | ⚠️ | 存在相似实现，当前配置仅提示 |
| 人工审批 | ✅ | 2/2 |

先复现 R008，核对相同场景下的失败断言。修复后推送新提交，检查会在新版本上重新运行。已经通过的其他检查和人工批准不能抵消失败。

## 项目设置

从[团队配置](https://github.com/Mryan2005/GPT-Skill-Software-Development-Framework/blob/main/.github/framework/approvals.yml)或[个人模板](https://github.com/Mryan2005/GPT-Skill-Software-Development-Framework/blob/main/plugins/software-development-framework/skills/software-development-framework/assets/approvals/personal.yml)开始。以下是自定义路径和提高团队审批要求的例子。

```yaml
version: 1
mode: team
risk:
  low: {approvals: 0}
  normal: {approvals: 1}
  high: {approvals: 3}
paths:
  auth: ["src/accounts/**"]
  architecture: ["src/billing/**"]
  api: ["packages/sdk/**"]
checks:
  reuse: required
```

- `checks` 支持 `required` 和 `advisory`。默认需求、设计、源码、测试、架构为必要检查，复用只作提示。
- `approvals` 的 `exclude_authors`、`require_write_access`、`dismiss_stale_approvals` 默认开启。个人版可用 `personal_confirm` 列出需要本人确认的变更类别。
- `paths` 可用 `api`、`database`、`auth`、`architecture`、`policy` 为特定仓库增加风险匹配。路径相对于仓库根目录。自动分析只是初筛，重要目录请显式列出。
- `timeout_minutes` 默认为 30，仅计算自动阶段。失败和超时策略固定为 `block`，`auto_merge` 固定为 `false`。修改规则的 PR 仍按目标分支已生效的版本审查。

## 从 Codex 操作

```text
/merge policy
/merge check
/merge review
/merge status
/merge
```

`policy` 和 `check` 分别查看已生效规则和本地已提交的变更。`review` 可通过获授权的公开评论发起复查，也可直接在 GitHub 重新运行。`status` 显示当前检查进度。单独的 `/merge` 需要明确的合并授权、对应当前提交的成功检查和绑定可信来源的 Ruleset。不会自动启用合并、修改规则或代点个人确认。

`/approve` 仍用于需求与设计。`/verify` 可先验证工作区中的需求。正式合并审查从 GitHub 独立取证，不接受本地自签的通过回执。
