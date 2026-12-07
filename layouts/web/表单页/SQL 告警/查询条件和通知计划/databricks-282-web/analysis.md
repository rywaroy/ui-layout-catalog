# Transaction Trigger

Databricks Web，web，截图 282。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/20a93774-b9c8-451f-804d-9afeca9ae106.webp)

## 用途与归类

核对告警查询、阈值、时间和通知。表单页 → SQL 告警 → 查询条件和通知计划。

## 布局顺序

标题 → 字段 → 侧栏 → 操作

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 字段 | Query / Trigger condition / Threshold / Schedule / Notifications | 录入配置 | 标签和输入框沿纵向对齐 |
| 侧栏 | Destinations | 查看上下文或邻近设置 | 使用独立侧栏区分辅助信息 |
| 操作 | Edit / Run | 执行当前任务 | 操作按钮在区块下沿靠右 |

## 可复用细节

标签和输入框沿纵向对齐。使用独立侧栏区分辅助信息。操作按钮在区块下沿靠右。

## 待验证

图表、输出表、查询和工作流节点使用静态示意。账户标识使用省略值。
