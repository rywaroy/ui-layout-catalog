# Hardware order details

Stripe Web，web，截图 365。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/1d7e352a-1b0c-49e7-9d7d-bc6fd8e53672.webp)

## 用途与归类

查看硬件订单与交付信息、商品费用和读卡器。Detail → Hardware → OrderSummaryAndProducts。

## 布局顺序

标题 → 左·目录 → 右·指标 → 右·目录 → 右·表格 → 右·列表

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 左·目录 | Terminal / Locations / Hardware orders | 从同组条目查找管理入口 | 各条目逐行排列 |
| 右·指标 | Date ordered / Shipping address | 比较主要绩效或活动数量 | 关键指标以等宽卡片排列 |
| 右·目录 | Account details / Tracking information | 从同组条目查找管理入口 | 各条目逐行排列 |
| 右·表格 | Order items,Item,Qty,Price,Total | 横向比较记录字段 | 表头与相应数据列对齐 |
| 右·列表 | Readers | 按条目定位内容或选择渠道 | 相关条目逐行堆叠 |

## 可复用细节

各条目逐行排列。关键指标以等宽卡片排列。表头与相应数据列对齐。相关条目逐行堆叠。

## 待验证

HTML 使用静态表格、图表和预览。标识、账号、身份、卡号与端点使用空白或文字占位，编程区仅展示静态结构。实际付款、账户配置和回调行为待验证。
