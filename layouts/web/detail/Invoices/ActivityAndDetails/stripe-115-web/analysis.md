# Invoice details

Stripe Web，web，截图 115。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/0197cc22-c36a-4182-a090-f97cae8570b1.webp)

## 用途与归类

检查发票状态、活动记录和右侧详情。Detail → Invoices → ActivityAndDetails。

## 布局顺序

标题 → 左·目录 → 中·提示 → 中·列表 → 中·表格 → 右·目录 → 右·动作

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 左·目录 | Billing / Overview / Invoices / Subscriptions | 从同组条目查找管理入口 | 各条目逐行排列 |
| 中·提示 | Invoice status | 读取补充说明或状态 | 提示独占一行并使用强调底色 |
| 中·列表 | Recent activity / Invoice prepared / Invoice sent | 按条目定位内容或选择渠道 | 相关条目逐行堆叠 |
| 中·表格 | Item details,Item,Quantity,Unit price,Amount | 横向比较记录字段 | 表头与相应数据列对齐 |
| 右·目录 | Details / Currency / Billing method / Customer / Metadata | 从同组条目查找管理入口 | 各条目逐行排列 |
| 右·动作 | Download PDF | 操作当前页面或进入下一步 | 按钮聚集在下方或内容末端 |

## 可复用细节

各条目逐行排列。提示独占一行并使用强调底色。相关条目逐行堆叠。表头与相应数据列对齐。按钮聚集在下方或内容末端。

## 待验证

HTML 使用静态表格、图表和预览。标识、账号、身份、卡号与端点使用空白或文字占位，编程区仅展示静态结构。实际付款、账户配置和回调行为待验证。
