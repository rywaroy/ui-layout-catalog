# Cost Management · Budgets

Snowflake，web，截图 245。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/abb71353-70c1-4e55-b426-b050f56bf8f6.webp)

## 用途与归类

核对信用点用量、预算边界及预测曲线。analytics-page → account-cost-budget-forecast。

## 布局顺序

导航及条件 → 用量 → 预算

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 导航及条件 | 管理标签、月份、预算动作 | 切换或设预算 | 顶部 |
| 用量 | Credits Used、Spend、Interval、预测图 | 比较消耗与预测 | 统计在图上 |
| 预算 | Budgets、空状态、创建 | 管理预算 | 图表之后 |

## 可复用细节

用量指标位于图表之前，预算列表独立承载新增与空状态。

## 待验证

截图支持可见结构。权限、运行状态、计费和跳转行为待验证。
