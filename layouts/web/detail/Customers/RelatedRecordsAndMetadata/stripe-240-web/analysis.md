# Customer details

Stripe Web，web，截图 240。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/7fffb043-c0dd-449c-8957-4dfe91ec6003.webp)

## 用途与归类

在客户详情并排查看订阅、支付记录和联系资料。Detail → Customers → RelatedRecordsAndMetadata。

## 布局顺序

标题 → 左·目录 → 中·表格 → 中·表格 → 中·列表 → 右·目录

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 左·目录 | Home / Customers / Billing | 从同组条目查找管理入口 | 各条目逐行排列 |
| 中·表格 | Subscriptions,Product,Status,Billing period | 横向比较记录字段 | 表头与相应数据列对齐 |
| 中·表格 | Payments,Amount,Status,Description,Date | 横向比较记录字段 | 表头与相应数据列对齐 |
| 中·列表 | Payment methods / Entitlements | 按条目定位内容或选择渠道 | 相关条目逐行堆叠 |
| 右·目录 | Insights / Details / Billing address / Tax status / Metadata | 从同组条目查找管理入口 | 各条目逐行排列 |

## 可复用细节

各条目逐行排列。表头与相应数据列对齐。相关条目逐行堆叠。

## 待验证

HTML 使用静态表格、图表和预览。标识、账号、身份、卡号与端点使用空白或文字占位，编程区仅展示静态结构。实际付款、账户配置和回调行为待验证。
