# Workbench · Overview

Stripe Web，web，截图 432。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/400477b6-08f3-4c70-8c24-66088ba715e8.webp)

## 用途与归类

检查 API 请求摘要、最近错误和开发资源。Developer → Workbench → OperationalOverview。

## 布局顺序

标题 → 左·目录 → 中·折线 → 中·列表 → 右·目录

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 左·目录 | API keys / API version | 从同组条目查找管理入口 | 各条目逐行排列 |
| 中·折线 | API requests | 查看指标随时间的变化 | 两组趋势在同一坐标区做比较 |
| 中·列表 | Event destinations | 按条目定位内容或选择渠道 | 相关条目逐行堆叠 |
| 右·目录 | Recent errors / Developer resources | 从同组条目查找管理入口 | 各条目逐行排列 |

## 可复用细节

各条目逐行排列。两组趋势在同一坐标区做比较。相关条目逐行堆叠。

## 待验证

HTML 使用静态表格、图表和预览。标识、账号、身份、卡号与端点使用空白或文字占位，编程区仅展示静态结构。实际付款、账户配置和回调行为待验证。
