# Billing overview

Stripe Web，web，截图 369。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/1267e89f-b0f4-420c-9b2e-e37ebb84dc23.webp)

## 用途与归类

从标签、周期筛选查看账单指标和报表下载。Analysis → Billing → KpiGridAndDownloads。

## 布局顺序

标题 → 左·目录 → 右·导航 → 右·筛选 → 右·折线 → 右·柱图 → 右·列表

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 左·目录 | Billing / Overview / Subscriptions / Invoices | 从同组条目查找管理入口 | 各条目逐行排列 |
| 右·导航 | Overview / Subscriptions / Churn / Collections / Benchmarking | 切换模块 | 导航标签集中排列 |
| 右·筛选 | Last 3 months | 切换选项、视图或检查设备 | 行内控件集中排列 |
| 右·折线 | MRR / ARPU | 查看指标随时间的变化 | 两组趋势在同一坐标区做比较 |
| 右·柱图 | MRR Growth,Month One,Month Two,Month Three | 比较不同时间或类别指标 | 每个柱形与对应标签对齐 |
| 右·列表 | Report downloads | 按条目定位内容或选择渠道 | 相关条目逐行堆叠 |

## 可复用细节

各条目逐行排列。导航标签集中排列。行内控件集中排列。两组趋势在同一坐标区做比较。每个柱形与对应标签对齐。相关条目逐行堆叠。

## 待验证

HTML 使用静态表格、图表和预览。标识、账号、身份、卡号与端点使用空白或文字占位，编程区仅展示静态结构。实际付款、账户配置和回调行为待验证。
