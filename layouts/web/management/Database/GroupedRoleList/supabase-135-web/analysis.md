# Database Roles

Supabase Web，web，截图 135。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/3e333546-8f23-4667-980e-17e0c6861164.webp)

## 用途与归类

通过角色搜索与状态分组选取数据库角色。Management → Database → GroupedRoleList。

## 布局顺序

标题 → 左·目录 → 右·字段 → 右·筛选 → 右·表格 → 右·动作

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 左·目录 | Tables / Extensions / Roles / Replication | 从同组条目查找管理入口 | 各条目逐行排列 |
| 右·字段 | Search roles | 填写、查找或发送内容 | 字段标签紧贴输入框 |
| 右·筛选 | All roles / Active roles | 切换选项、视图或检查设备 | 行内控件集中排列 |
| 右·表格 | Roles,Role,Description,Active connections | 横向比较记录字段 | 表头与相应数据列对齐 |
| 右·动作 | Add role | 操作当前页面或进入下一步 | 按钮聚集在下方或内容末端 |

## 可复用细节

各条目逐行排列。字段标签紧贴输入框。行内控件集中排列。表头与相应数据列对齐。按钮聚集在下方或内容末端。

## 待验证

HTML 使用静态表格、图表与示意数据。真实密钥、用户身份、地址、连接串和查询内容留空或使用文字占位。查询执行、写入和外部身份连接行为待验证。
