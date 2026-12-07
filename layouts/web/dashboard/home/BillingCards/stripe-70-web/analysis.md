# Your overview · Billing activity

Stripe Web，web，截图 70。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/319a536e-642f-40bb-80f5-44176e143bf6.webp)

## 用途与归类

浏览账单活动、付款失败与新客户卡片。Dashboard → Home → BillingCards。

## 布局顺序

标题 → 左·目录 → 右·筛选 → 右·折线 → 右·横柱 → 右·列表

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 左·目录 | Home / Billing / Customers / Reporting | 从同组条目查找管理入口 | 各条目逐行排列 |
| 右·筛选 | Last 7 days | 切换选项、视图或检查设备 | 行内控件集中排列 |
| 右·折线 | New customers / Failed payments | 查看指标随时间的变化 | 两组趋势在同一坐标区做比较 |
| 右·横柱 | Paid,76 / Open,48 / Void,12 | 比较各项数值 | 标签和对应的横向条形对齐 |
| 右·列表 | Outstanding invoices / Invoice reminders | 按条目定位内容或选择渠道 | 相关条目逐行堆叠 |

## 可复用细节

各条目逐行排列。行内控件集中排列。两组趋势在同一坐标区做比较。标签和对应的横向条形对齐。相关条目逐行堆叠。

## 待验证

HTML 使用静态表格、图表和预览。标识、账号、身份、卡号与端点使用空白或文字占位，编程区仅展示静态结构。实际付款、账户配置和回调行为待验证。
