# Query History

Snowflake，web，截图 4。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/de086dd9-9aaf-472f-acb2-0b7e22201c57.webp)

## 用途与归类

按范围筛看账户查询的状态、角色和耗时。monitoring → query-history-filtered-table。

## 布局顺序

类型与条件 → 查询表

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 类型与条件 | Individual Queries、Grouped Queries、Role、User、时间、Filters | 缩小范围 | 顶部两行 |
| 查询表 | SQL Text、Query ID、Status、Role、Warehouse、Duration | 定位和打开查询 | 多列 |

## 可复用细节

时间、角色、用户筛选与列选择独立留在表头之上。

## 待验证

截图支持可见结构。权限、运行状态、计费和跳转行为待验证。
