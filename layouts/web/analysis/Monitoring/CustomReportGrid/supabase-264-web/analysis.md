# Reports

Supabase Web，web，截图 264。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/93e5a0ff-8d4e-4b8b-98eb-b21b1da91a1b.webp)

## 用途与归类

在自定义报表区查看监控图卡网格和添加入口。Analysis → Monitoring → CustomReportGrid。

## 布局顺序

标题 → 左·目录 → 右·筛选 → 右·宫格 → 右·动作

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 左·目录 | Custom reports / Auth / Database / Query Performance | 从同组条目查找管理入口 | 各条目逐行排列 |
| 右·筛选 | Last hour / Date range | 切换选项、视图或检查设备 | 行内控件集中排列 |
| 右·宫格 | Realtime connection requests / Auth requests / API requests / Storage requests | 浏览快捷入口、媒体或卡片 | 以等宽卡片横向排列 |
| 右·动作 | Add Report Block | 操作当前页面或进入下一步 | 按钮聚集在下方或内容末端 |

## 可复用细节

各条目逐行排列。行内控件集中排列。以等宽卡片横向排列。按钮聚集在下方或内容末端。

## 待验证

HTML 使用静态表格、图表与示意数据。真实密钥、用户身份、地址、连接串和查询内容留空或使用文字占位。查询执行、写入和外部身份连接行为待验证。
