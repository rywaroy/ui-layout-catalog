# SQL Worksheet

Snowflake，web，截图 1。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/6d266c83-d71f-4235-9453-0cbb9e8f9f75.webp)

## 用途与归类

浏览数据库对象并编辑工作表 SQL。editor-page → sql-worksheet-object-browser。

## 布局顺序

对象栏 → 工作区

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 对象栏 | Databases、Worksheets、数据库层级 | 查找并插入对象 | 左窄栏 |
| 工作区 | 工作表页签、角色、Warehouse、Share、Run、SQL 区 | 编辑和运行查询 | 主视口 |

## 可复用细节

对象树和代码分别滚动，连接上下文与执行动作位于编辑顶部。

## 待验证

截图支持可见结构。权限、运行状态、计费和跳转行为待验证。
