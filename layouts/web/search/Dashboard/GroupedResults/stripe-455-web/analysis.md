# Search results

Stripe Web，web，截图 455。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/22358f17-e42d-44c7-8ce1-b7cf87f580df.webp)

## 用途与归类

在各资源分组中查询匹配的客户、账单和支付。Search → Dashboard → GroupedResults。

## 布局顺序

标题 → 左·目录 → 右·表格 → 右·表格 → 右·表格 → 右·表格

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 左·目录 | Home / Transactions / Customers / Product catalogue | 从同组条目查找管理入口 | 各条目逐行排列 |
| 右·表格 | Customers,Name,Email,Created | 横向比较记录字段 | 表头与相应数据列对齐 |
| 右·表格 | Invoices,Amount,Status,Date | 横向比较记录字段 | 表头与相应数据列对齐 |
| 右·表格 | Subscriptions,Customer,Plan,Status | 横向比较记录字段 | 表头与相应数据列对齐 |
| 右·表格 | Payments,Amount,Status,Date | 横向比较记录字段 | 表头与相应数据列对齐 |

## 可复用细节

各条目逐行排列。表头与相应数据列对齐。

## 待验证

HTML 使用静态表格、图表和预览。标识、账号、身份、卡号与端点使用空白或文字占位，编程区仅展示静态结构。实际付款、账户配置和回调行为待验证。
