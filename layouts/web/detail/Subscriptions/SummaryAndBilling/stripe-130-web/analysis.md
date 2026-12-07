# Subscription details

Stripe Web，web，截图 130。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/d6199e59-c2df-4916-9bc6-1da7b65019a7.webp)

## 用途与归类

查阅订阅状态、计费时间和下方定价表。Detail → Subscriptions → SummaryAndBilling。

## 布局顺序

标题 → 左·目录 → 右·提示 → 右·列表 → 右·表格 → 右·表格

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 左·目录 | Billing / Subscriptions / Invoices / Usage | 从同组条目查找管理入口 | 各条目逐行排列 |
| 右·提示 | Subscription status | 读取补充说明或状态 | 提示独占一行并使用强调底色 |
| 右·列表 | Customer / Billing method / Start date / Next invoice | 按条目定位内容或选择渠道 | 相关条目逐行堆叠 |
| 右·表格 | Pricing,Product,Price,Quantity,Subscription item | 横向比较记录字段 | 表头与相应数据列对齐 |
| 右·表格 | Invoices,Invoice,Status,Amount,Due | 横向比较记录字段 | 表头与相应数据列对齐 |

## 可复用细节

各条目逐行排列。提示独占一行并使用强调底色。相关条目逐行堆叠。表头与相应数据列对齐。

## 待验证

HTML 使用静态表格、图表和预览。标识、账号、身份、卡号与端点使用空白或文字占位，编程区仅展示静态结构。实际付款、账户配置和回调行为待验证。
