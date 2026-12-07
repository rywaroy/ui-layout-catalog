# Subscriptions

Stripe Web，web，截图 376。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/7d68c315-a4a2-4976-a0cf-9e8a072018d3.webp)

## 用途与归类

按账单状态和过滤条件浏览订阅列表。Management → Billing → SubscriptionsTable。

## 布局顺序

标题 → 左·目录 → 右·导航 → 右·提示 → 右·筛选 → 右·表格

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 左·目录 | Billing / Overview / Subscriptions / Invoices | 从同组条目查找管理入口 | 各条目逐行排列 |
| 右·导航 | All subscriptions / Test clocks / Migrations | 切换模块 | 导航标签集中排列 |
| 右·提示 | Learn how to set up subscriptions | 读取补充说明或状态 | 提示独占一行并使用强调底色 |
| 右·筛选 | Status / Collection method / Price / Create date | 切换选项、视图或检查设备 | 行内控件集中排列 |
| 右·表格 | Subscriptions,Customer,Status,Product,Billing date,Created | 横向比较记录字段 | 表头与相应数据列对齐 |

## 可复用细节

各条目逐行排列。导航标签集中排列。提示独占一行并使用强调底色。行内控件集中排列。表头与相应数据列对齐。

## 待验证

HTML 使用静态表格、图表和预览。标识、账号、身份、卡号与端点使用空白或文字占位，编程区仅展示静态结构。实际付款、账户配置和回调行为待验证。
