# Cortex Analyst · Monitoring

Snowflake，web，截图 223。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/deb5e90f-37b2-4b25-9f94-b146b0a73797.webp)

## 用途与归类

按语义模型筛选请求并在同页核对详情。monitoring → semantic-model-query-review。

## 布局顺序

导航和筛选 → 请求记录 → 记录详情

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 导航和筛选 | Semantic Model、Monitoring、User、Feedback、Request ID | 缩小范围 | 标题及表上 |
| 请求记录 | Request、Model、Input、Output、Feedback、Time | 选择详情 | 左侧表格 |
| 记录详情 | 选中请求信息 | 查阅 | 右留白面板 |

## 可复用细节

请求台账左侧保留条件和反馈，详情需选中后才占据右区。

## 待验证

截图支持可见结构。权限、运行状态、计费和跳转行为待验证。
