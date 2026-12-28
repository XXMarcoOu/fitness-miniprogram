# 后端 · 预留

先按一个服务内的多个模块组织，当前没有可执行入口。接口输入输出的公共约定放在 [contracts](../contracts/README.md)。

| 目录 | 职责 |
|---|---|
| `app/api/` | 接收请求，区分业务空结果和服务异常 |
| `app/modules/users/` | 账号、训练目标、可撤回的长期偏好 |
| `app/modules/exercises/`、`knowledge/` | 动作查询、教学、来源与审核状态 |
| `app/modules/plans/`、`recommendations/` | 模板、计划约束、替代候选和排序理由 |
| `app/modules/sessions/` | 开练快照、训练进度、确认替换和结束 |
| `app/modules/records/`、`statistics/` | 实际组、修订、历史与统计口径 |
| `app/storage/`、`migrations/` | 数据访问、建表及版本迁移 |
| `app/integrations/` | 后续 AI 问答与运动感知的对接位置 |

查看候选不应修改训练。保存实际成绩时区分训练、计划位置、组和实际动作。导入公共内容不应覆盖个人训练数据。
