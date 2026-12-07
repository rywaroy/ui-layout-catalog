# Project dashboard

Supabase Web，web，截图 24。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/dce52987-e397-446c-bdf6-9c87f0d88654.webp)

## 用途与归类

并列查看数据库、身份验证、存储和实时服务指标。Dashboard → Project → ModuleMetricsAndLibraries。

## 布局顺序

标题 → 左·目录 → 右·筛选 → 右·指标与柱图 → 右·宫格

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 左·目录 | Home / Table Editor / SQL Editor / Database / Authentication / Storage | 从同组条目查找管理入口 | 各条目逐行排列 |
| 右·筛选 | API Stats / Realtime | 切换选项、视图或检查设备 | 行内控件集中排列 |
| 右·指标与柱图 | Database / Auth / Storage / Realtime | 比较各模块请求量 | 四张等宽卡片内分别放置模块标签和微型柱图 |
| 右·宫格 | Client Libraries / JavaScript / Flutter / Python / Swift | 浏览快捷入口、媒体或卡片 | 以等宽卡片横向排列 |

## 可复用细节

各条目逐行排列。行内控件集中排列。关键指标以等宽卡片排列。每个柱形与对应的标签对齐。以等宽卡片横向排列。

## 待验证

HTML 使用静态表格、图表与示意数据。真实密钥、用户身份、地址、连接串和查询内容留空或使用文字占位。查询执行、写入和外部身份连接行为待验证。
