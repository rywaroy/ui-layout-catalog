# Your overview

Stripe Web，web，截图 1。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/20774336-c694-4eab-918f-59eeb3c0fd28.webp)

## 用途与归类

从模块卡对照收入、失败支付和新增客户。Dashboard → Home → MetricMosaic。

## 布局顺序

标题 → 左·目录 → 右·筛选 → 右·横柱 → 右·折线 → 右·列表

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 左·目录 | Home / Transactions / Customers / Billing / Reporting | 从同组条目查找管理入口 | 各条目逐行排列 |
| 右·筛选 | Last 7 days / Compare / Add / Edit | 切换选项、视图或检查设备 | 行内控件集中排列 |
| 右·横柱 | Succeeded,86 / Requires action,12 / Failed,2 | 比较各项数值 | 标签和对应的横向条形对齐 |
| 右·折线 | Gross volume / Net volume | 查看指标随时间的变化 | 两组趋势在同一坐标区做比较 |
| 右·列表 | Failed payments / New customers | 按条目定位内容或选择渠道 | 相关条目逐行堆叠 |

## 可复用细节

各条目逐行排列。行内控件集中排列。标签和对应的横向条形对齐。两组趋势在同一坐标区做比较。相关条目逐行堆叠。

## 待验证

HTML 使用静态表格、图表和预览。标识、账号、身份、卡号与端点使用空白或文字占位，编程区仅展示静态结构。实际付款、账户配置和回调行为待验证。
