# Payment details

Stripe Web，web，截图 222。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/5384f5ae-3457-4537-93c6-b609a38124d5.webp)

## 用途与归类

查看交易时间线、金额和右侧标识信息。Detail → Payments → TimelineAndMetadata。

## 布局顺序

标题 → 左·目录 → 中·列表 → 中·表格 → 中·列表 → 右·目录 → 右·动作

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 左·目录 | Transactions / Payments / Disputes | 从同组条目查找管理入口 | 各条目逐行排列 |
| 中·列表 | Payment succeeded / Payment started / Payment intent created | 按条目定位内容或选择渠道 | 相关条目逐行堆叠 |
| 中·表格 | Payment breakdown,Line,Amount | 横向比较记录字段 | 表头与相应数据列对齐 |
| 中·列表 | Payment method | 按条目定位内容或选择渠道 | 相关条目逐行堆叠 |
| 右·目录 | Details / Description / Latest charge / Customer | 从同组条目查找管理入口 | 各条目逐行排列 |
| 右·动作 | Refund | 操作当前页面或进入下一步 | 按钮聚集在下方或内容末端 |

## 可复用细节

各条目逐行排列。相关条目逐行堆叠。表头与相应数据列对齐。按钮聚集在下方或内容末端。

## 待验证

HTML 使用静态表格、图表和预览。标识、账号、身份、卡号与端点使用空白或文字占位，编程区仅展示静态结构。实际付款、账户配置和回调行为待验证。
