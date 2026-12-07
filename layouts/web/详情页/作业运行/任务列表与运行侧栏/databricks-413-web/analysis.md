# Job Run Tasks

Databricks Web，web，截图 413。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/127d628f-c02a-4db0-a837-3cbb32a00c11.webp)

## 用途与归类

用表格对照作业任务的结果和耗时。详情页 → 作业运行 → 任务列表与运行侧栏。

## 布局顺序

标题 → 选项卡 → 表格 → 列表 → 侧栏

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 选项卡 | Graph / Timeline / List | 切换视图或步骤 | 横向标识当前区段 |
| 表格 | Status,Task,Type,Run ID,Start time,Duration | 对照结构化数据 | 列标题与内容列对齐 |
| 列表 | retail_job / task_2 / multiple_tasks | 扫描具体数据条目 | 相同节奏的行可连续浏览 |
| 侧栏 | Job run details / Compute | 查看上下文或邻近设置 | 使用独立侧栏区分辅助信息 |

## 可复用细节

横向标识当前区段。列标题与内容列对齐。相同节奏的行可连续浏览。使用独立侧栏区分辅助信息。

## 待验证

图表、输出表、查询和工作流节点使用静态示意。账户标识使用省略值。
