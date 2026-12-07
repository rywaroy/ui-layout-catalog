# Job Run Details

Databricks Web，web，截图 411。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/bab24100-a02c-4f7a-80fe-12e8d8749bd5.webp)

## 用途与归类

从依赖图查看各任务运行结果。详情页 → 作业运行 → 任务状态图与运行侧栏。

## 布局顺序

标题 → 选项卡 → 工作流 → 侧栏

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 选项卡 | Graph / Timeline / List | 切换视图或步骤 | 横向标识当前区段 |
| 工作流 | retail_job succeeded / task_2 succeeded / multiple_tasks | 查看工作流步骤 | 节点上下连接形成路径 |
| 侧栏 | Job run details / Compute / Environments | 查看上下文或邻近设置 | 使用独立侧栏区分辅助信息 |

## 可复用细节

横向标识当前区段。节点上下连接形成路径。使用独立侧栏区分辅助信息。

## 待验证

图表、输出表、查询和工作流节点使用静态示意。账户标识使用省略值。
