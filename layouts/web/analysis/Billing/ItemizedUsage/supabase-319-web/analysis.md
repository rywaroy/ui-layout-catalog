# Billing breakdown

Supabase Web，web，截图 319。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/1e71a591-39b4-484f-86c1-36923c01f671.webp)

## 用途与归类

对照每类计费用量与资源配额。Analysis → Billing → ItemizedUsage。

## 布局顺序

标题 → 左·目录 → 右·指标 → 右·表格 → 右·目录

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 左·目录 | Project Settings / Subscription / Usage / Invoices | 从同组条目查找管理入口 | 各条目逐行排列 |
| 右·指标 | Included usage | 比较主要绩效或活动数量 | 关键指标以等宽卡片排列 |
| 右·表格 | Usage,Resource,Included,Used,Remaining | 横向比较记录字段 | 表头与相应数据列对齐 |
| 右·目录 | Database space / Storage space / Realtime messages / Egress | 从同组条目查找管理入口 | 各条目逐行排列 |

## 可复用细节

各条目逐行排列。关键指标以等宽卡片排列。表头与相应数据列对齐。

## 待验证

HTML 使用静态表格、图表与示意数据。真实密钥、用户身份、地址、连接串和查询内容留空或使用文字占位。查询执行、写入和外部身份连接行为待验证。
