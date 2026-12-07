# Sample Pipeline Run

Databricks Web，web，截图 486。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/c3f5d0a1-75c9-418f-874e-7628f6f98b3d.webp)

## 用途与归类

跟踪管道运行阶段并查阅日志和错误。详情页 → 管道运行 → 进度和事件日志。

## 布局顺序

标题 → 选项卡 → 工作流 → 表格 → 列表 → 侧栏

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 选项卡 | Pipeline / Event log / Metrics | 切换视图或步骤 | 横向标识当前区段 |
| 工作流 | Initializing / Updating pipelines / Waiting for resources / Error | 查看工作流步骤 | 节点上下连接形成路径 |
| 表格 | Timestamp,Level,Event type,Message | 对照结构化数据 | 列标题与内容列对齐 |
| 列表 | Event log | 扫描具体数据条目 | 相同节奏的行可连续浏览 |
| 侧栏 | Pipeline details | 查看上下文或邻近设置 | 使用独立侧栏区分辅助信息 |

## 可复用细节

横向标识当前区段。节点上下连接形成路径。列标题与内容列对齐。相同节奏的行可连续浏览。使用独立侧栏区分辅助信息。

## 待验证

图表、输出表、查询和工作流节点使用静态示意。账户标识使用省略值。
