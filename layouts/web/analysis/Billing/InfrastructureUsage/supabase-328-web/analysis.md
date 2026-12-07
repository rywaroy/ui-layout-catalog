# Usage

Supabase Web，web，截图 328。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/f53d8edf-4a3e-4c9d-b2a1-9f316a52fd88.webp)

## 用途与归类

查阅基础设施资源的分区图与用量摘要。Analysis → Billing → InfrastructureUsage。

## 布局顺序

标题 → 左·目录 → 右·导航 → 右·筛选 → 右·折线 → 右·柱图 → 右·目录

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 左·目录 | Subscription / Usage / Invoices | 从同组条目查找管理入口 | 各条目逐行排列 |
| 右·导航 | Infrastructure / Requests / Storage / Egress | 切换模块 | 导航标签集中排列 |
| 右·筛选 | Project / Date range | 切换选项、视图或检查设备 | 行内控件集中排列 |
| 右·折线 | CPU utilisation | 查看指标随时间的变化 | 两组趋势在同一坐标区做比较 |
| 右·柱图 | Memory utilisation,Day 1,Day 2,Day 3 | 比较不同来源或时点的指标 | 每个柱形与对应的标签对齐 |
| 右·目录 | Disk I/O Bandwidth | 从同组条目查找管理入口 | 各条目逐行排列 |

## 可复用细节

各条目逐行排列。导航标签集中排列。行内控件集中排列。两组趋势在同一坐标区做比较。每个柱形与对应的标签对齐。

## 待验证

HTML 使用静态表格、图表与示意数据。真实密钥、用户身份、地址、连接串和查询内容留空或使用文字占位。查询执行、写入和外部身份连接行为待验证。
