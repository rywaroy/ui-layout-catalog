# Billing overview · Churn

Stripe Web，web，截图 370。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/64595711-34c1-425a-9acf-18fd0e7646e0.webp)

## 用途与归类

比较流失率与留存队列表。Analysis → Billing → ChurnDashboard。

## 布局顺序

标题 → 左·目录 → 右·导航 → 右·指标 → 右·折线 → 右·表格

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 左·目录 | Billing / Overview / Subscriptions / Invoices | 从同组条目查找管理入口 | 各条目逐行排列 |
| 右·导航 | Overview / Subscriptions / Churn / Collections | 切换模块 | 导航标签集中排列 |
| 右·指标 | Subscriber churn rate / Churned revenue | 比较主要绩效或活动数量 | 关键指标以等宽卡片排列 |
| 右·折线 | Gross MRR churn / Churned subscribers | 查看指标随时间的变化 | 两组趋势在同一坐标区做比较 |
| 右·表格 | Subscriber retention,Month,Cohort,Retention | 横向比较记录字段 | 表头与相应数据列对齐 |

## 可复用细节

各条目逐行排列。导航标签集中排列。关键指标以等宽卡片排列。两组趋势在同一坐标区做比较。表头与相应数据列对齐。

## 待验证

HTML 使用静态表格、图表和预览。标识、账号、身份、卡号与端点使用空白或文字占位，编程区仅展示静态结构。实际付款、账户配置和回调行为待验证。
