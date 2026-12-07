# Copy History

Snowflake，web，截图 230。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/f234a872-2148-4433-997d-9d9181cacd0b.webp)

## 用途与归类

比较复制活动时间范围、载入状态与来源。monitoring → copy-history-timeline-and-table。

## 布局顺序

监控条件 → 图表及表格

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 监控条件 | 时间范围、Status、Database、Pipe | 筛选活动 | 顶栏 |
| 图表及表格 | 时间分布、File Name、Loaded、Status、Rows、Database、Table | 核对载入 | 图上表下 |

## 可复用细节

时间概览先展示分布，复制明细在下用表格列出来源和行数。

## 待验证

截图支持可见结构。权限、运行状态、计费和跳转行为待验证。
