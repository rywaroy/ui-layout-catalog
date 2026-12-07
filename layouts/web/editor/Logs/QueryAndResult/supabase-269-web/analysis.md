# Logs Explorer

Supabase Web，web，截图 269。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/f4acc416-1f9a-4650-971f-946be7caee83.webp)

## 用途与归类

在日志查询区设置时间窗口并检查检索结果。Editor → Logs → QueryAndResult。

## 布局顺序

标题 → 左·目录 → 右·筛选 → 右·代码 → 右·表格 → 右·动作

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 左·目录 | Home / Logs Explorer / Saved Queries / Templates / API Gateway / Postgres | 从同组条目查找管理入口 | 各条目逐行排列 |
| 右·筛选 | Load source / Templates / Date range / Chart | 切换选项、视图或检查设备 | 行内控件集中排列 |
| 右·代码 | Log query placeholder | 定位查询、请求数据或示例输出 | 等宽占位文字位于独立区域 |
| 右·表格 | Results,Timestamp,Level,Message | 横向比较记录字段 | 表头与相应数据列对齐 |
| 右·动作 | Run / Export | 操作当前页面或进入下一步 | 按钮聚集在下方或内容末端 |

## 可复用细节

各条目逐行排列。行内控件集中排列。等宽占位文字位于独立区域。表头与相应数据列对齐。按钮聚集在下方或内容末端。

## 待验证

HTML 使用静态表格、图表与示意数据。真实密钥、用户身份、地址、连接串和查询内容留空或使用文字占位。查询执行、写入和外部身份连接行为待验证。
