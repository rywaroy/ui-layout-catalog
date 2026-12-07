# API Gateway logs

Supabase Web，web，截图 289。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/9efaf71f-9e17-47d8-8fd4-1f40919ec730.webp)

## 用途与归类

在事件时间图下选择日志并检查右栏请求元数据。Detail → Logs → TimelineListAndInspector。

## 布局顺序

标题 → 左·目录 → 中·筛选 → 中·柱图 → 中·表格 → 右·目录 → 右·代码

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 左·目录 | Logs Explorer / API Gateway / Postgres / Auth / Storage | 从同组条目查找管理入口 | 各条目逐行排列 |
| 中·筛选 | Date range / Search / Status | 切换选项、视图或检查设备 | 行内控件集中排列 |
| 中·柱图 | Log events,10am,11am,12pm | 比较不同来源或时点的指标 | 每个柱形与对应的标签对齐 |
| 中·表格 | Events,Time,Status,Path | 横向比较记录字段 | 表头与相应数据列对齐 |
| 右·目录 | Event / Request / Response | 从同组条目查找管理入口 | 各条目逐行排列 |
| 右·代码 | Request metadata placeholder | 定位查询、请求数据或示例输出 | 等宽占位文字位于独立区域 |

## 可复用细节

各条目逐行排列。行内控件集中排列。每个柱形与对应的标签对齐。表头与相应数据列对齐。等宽占位文字位于独立区域。

## 待验证

HTML 使用静态表格、图表与示意数据。真实密钥、用户身份、地址、连接串和查询内容留空或使用文字占位。查询执行、写入和外部身份连接行为待验证。
