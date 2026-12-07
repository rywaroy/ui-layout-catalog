# Provider configuration

Supabase Web，web，截图 187。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/7aa4a476-0cfd-4abe-ab9e-da8cd6e122c0.webp)

## 用途与归类

展开外部提供方并检查标识、密钥与回调字段位置。Settings → Auth → ProviderExpandedForm。

## 布局顺序

标题 → 左·目录 → 右·多选 → 右·字段 → 右·密码 → 右·动作

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 左·目录 | Users / Policies / Providers / Email Templates / URL Configuration | 从同组条目查找管理入口 | 各条目逐行排列 |
| 右·多选 | Enable sign-in with this provider | 逐项确认或切换设置 | 复选框与文字逐行对齐 |
| 右·字段 | Client ID / Redirect URI | 填写、查找或发送内容 | 字段标签紧贴输入框 |
| 右·密码 | Client secret | 设置账户密码 | 单行密码输入位于步骤说明后 |
| 右·动作 | Cancel / Save | 操作当前页面或进入下一步 | 按钮聚集在下方或内容末端 |

## 可复用细节

各条目逐行排列。复选框与文字逐行对齐。字段标签紧贴输入框。单行密码输入位于步骤说明后。按钮聚集在下方或内容末端。

## 待验证

HTML 使用静态表格、图表与示意数据。真实密钥、用户身份、地址、连接串和查询内容留空或使用文字占位。查询执行、写入和外部身份连接行为待验证。
