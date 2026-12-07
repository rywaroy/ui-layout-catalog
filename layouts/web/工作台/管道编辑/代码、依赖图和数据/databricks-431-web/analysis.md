# Sample Pipeline Editor

Databricks Web，web，截图 431。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/9d41927c-4739-453a-8f17-3f1d05fed44b.webp)

## 用途与归类

编辑转换脚本并检查依赖图和输出数据。工作台 → 管道编辑 → 代码、依赖图和数据。

## 布局顺序

标题 → 侧栏 → 代码 → 工作流 → 表格 → 列表

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 侧栏 | Pipeline files / Transforms | 查看上下文或邻近设置 | 使用独立侧栏区分辅助信息 |
| 代码 | Pipeline transformation SQL | 阅读代码示意 | 等宽文本区域与周边工具分离 |
| 工作流 | Source table / Transform / Output table | 查看工作流步骤 | 节点上下连接形成路径 |
| 表格 | Product Category,Total Sales | 对照结构化数据 | 列标题与内容列对齐 |
| 列表 | Output rows | 扫描具体数据条目 | 相同节奏的行可连续浏览 |

## 可复用细节

使用独立侧栏区分辅助信息。等宽文本区域与周边工具分离。节点上下连接形成路径。列标题与内容列对齐。相同节奏的行可连续浏览。

## 待验证

图表、输出表、查询和工作流节点使用静态示意。账户标识使用省略值。
