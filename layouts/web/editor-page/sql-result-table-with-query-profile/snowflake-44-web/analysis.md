# Worksheet · Results

Snowflake，web，截图 44。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/275b89a5-9efe-4c5d-b54f-b00787e570d5.webp)

## 用途与归类

在编辑 SQL 时查看结果表与查询执行统计。editor-page → sql-result-table-with-query-profile。

## 布局顺序

编辑区 → 查询输出 → 执行详情

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 编辑区 | SQL 与 Run | 编写运行 | 上半 |
| 查询输出 | Results、Search、列标题、单元格 | 查阅结果 | 下方主区 |
| 执行详情 | Query Details、Status、Rows、耗时、Query Profile | 核查执行 | 右栏 |

## 可复用细节

结果表和执行摘要并排，代码区始终独立位于上方。

## 待验证

截图支持可见结构。权限、运行状态、计费和跳转行为待验证。
