# Database Roles · Role details

Supabase Web，web，截图 146。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/ba7a660b-56ab-4b64-88c4-f765d21298eb.webp)

## 用途与归类

展开角色行查看权限开关和保存位置。Settings → Database → InlineRolePermissions。

## 布局顺序

标题 → 左·目录 → 右·字段 → 右·目录 → 右·多选 → 右·动作

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 左·目录 | Tables / Extensions / Roles / Replication | 从同组条目查找管理入口 | 各条目逐行排列 |
| 右·字段 | Search roles | 填写、查找或发送内容 | 字段标签紧贴输入框 |
| 右·目录 | Other database roles / Sample role | 从同组条目查找管理入口 | 各条目逐行排列 |
| 右·多选 | User can login / User can create roles / User can create databases | 逐项确认或切换设置 | 复选框与文字逐行对齐 |
| 右·动作 | Cancel / Save | 操作当前页面或进入下一步 | 按钮聚集在下方或内容末端 |

## 可复用细节

各条目逐行排列。字段标签紧贴输入框。复选框与文字逐行对齐。按钮聚集在下方或内容末端。

## 待验证

HTML 使用静态表格、图表与示意数据。真实密钥、用户身份、地址、连接串和查询内容留空或使用文字占位。查询执行、写入和外部身份连接行为待验证。
