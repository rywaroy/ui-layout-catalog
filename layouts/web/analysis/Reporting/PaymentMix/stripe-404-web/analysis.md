# Payment methods

Stripe Web，web，截图 404。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/2c862378-f256-434b-b47d-f8f0d992a3ca.webp)

## 用途与归类

用时间、柱形及占比图查看支付方式组合。Analysis → Reporting → PaymentMix。

## 布局顺序

标题 → 左·目录 → 右·筛选 → 右·折线 → 右·柱图 → 右·环图

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 左·目录 | Reporting / Overview / Payment methods | 从同组条目查找管理入口 | 各条目逐行排列 |
| 右·筛选 | Date range / Currency / Filter | 切换选项、视图或检查设备 | 行内控件集中排列 |
| 右·折线 | Gross volume | 查看指标随时间的变化 | 两组趋势在同一坐标区做比较 |
| 右·柱图 | Average order value,Card,Wallet | 比较不同时间或类别指标 | 每个柱形与对应标签对齐 |
| 右·环图 | Share of payment methods,Card,Wallet | 比较多组占比 | 占比色环与对应图例并列 |

## 可复用细节

各条目逐行排列。行内控件集中排列。两组趋势在同一坐标区做比较。每个柱形与对应标签对齐。占比色环与对应图例并列。

## 待验证

HTML 使用静态表格、图表和预览。标识、账号、身份、卡号与端点使用空白或文字占位，编程区仅展示静态结构。实际付款、账户配置和回调行为待验证。
