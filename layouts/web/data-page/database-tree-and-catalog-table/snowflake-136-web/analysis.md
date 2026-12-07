# Databases

Snowflake，web，截图 136。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/c2ef6506-9607-466e-9454-27db3e2e2fad.webp)

## 用途与归类

通过树和列表查找数据库对象。data-page → database-tree-and-catalog-table。

## 布局顺序

对象树 → 目录工具 → 数据库列表

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 对象树 | 搜索、数据库和子对象 | 沿层级浏览 | 独立左栏 |
| 目录工具 | Database、Search、Source | 创建、检索和筛选 | 主栏表头附近 |
| 数据库列表 | Name、Source、Owner、Created | 打开对象 | 密集表格 |

## 可复用细节

树适合位置查找，表格适合对比来源与所有者。

## 待验证

截图支持可见结构。权限、运行状态、计费和跳转行为待验证。
