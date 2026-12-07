# Authentication · Users

Supabase Web，web，截图 165。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/086062d2-6fe8-4cea-b4f2-7973db4ea1e0.webp)

## 用途与归类

通过搜索和用户类型筛查身份验证列表。Management → Auth → UserTableAndFilters。

## 布局顺序

标题 → 左·目录 → 右·字段 → 右·筛选 → 右·表格 → 右·动作

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 左·目录 | Users / Policies / Providers / Email Templates / URL Configuration | 从同组条目查找管理入口 | 各条目逐行排列 |
| 右·字段 | Search for email or username | 填写、查找或发送内容 | 字段标签紧贴输入框 |
| 右·筛选 | All users / Invite status | 切换选项、视图或检查设备 | 行内控件集中排列 |
| 右·表格 | Users,Email,Phone,Provider,Created,Last sign-in | 横向比较记录字段 | 表头与相应数据列对齐 |
| 右·动作 | Invite user | 操作当前页面或进入下一步 | 按钮聚集在下方或内容末端 |

## 可复用细节

各条目逐行排列。字段标签紧贴输入框。行内控件集中排列。表头与相应数据列对齐。按钮聚集在下方或内容末端。

## 待验证

HTML 使用静态表格、图表与示意数据。真实密钥、用户身份、地址、连接串和查询内容留空或使用文字占位。查询执行、写入和外部身份连接行为待验证。
