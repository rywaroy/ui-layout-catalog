# Create a wrapper

Supabase Web，web，截图 155。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/c8a81609-7ea7-4381-b8b5-ae8981d6dbd3.webp)

## 用途与归类

核对连接器配置、认证字段与外部表区块。Settings → Database → WrapperForm。

## 布局顺序

标题 → 左·目录 → 右·字段 → 右·密码 → 右·表格 → 右·动作

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 左·目录 | Database / Tables / Extensions / Roles / Wrappers | 从同组条目查找管理入口 | 各条目逐行排列 |
| 右·字段 | Wrapper name / Service URL | 填写、查找或发送内容 | 字段标签紧贴输入框 |
| 右·密码 | Secret key | 设置账户密码 | 单行密码输入位于步骤说明后 |
| 右·表格 | Foreign tables,Name,Schema,Options | 横向比较记录字段 | 表头与相应数据列对齐 |
| 右·动作 | Add foreign table / Save | 操作当前页面或进入下一步 | 按钮聚集在下方或内容末端 |

## 可复用细节

各条目逐行排列。字段标签紧贴输入框。单行密码输入位于步骤说明后。表头与相应数据列对齐。按钮聚集在下方或内容末端。

## 待验证

HTML 使用静态表格、图表与示意数据。真实密钥、用户身份、地址、连接串和查询内容留空或使用文字占位。查询执行、写入和外部身份连接行为待验证。
