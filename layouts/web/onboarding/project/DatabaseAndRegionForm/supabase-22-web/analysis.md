# Create a new project

Supabase Web，web，截图 22。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/f9b2300f-e8d8-4bba-8c3a-be53f45ce69a.webp)

## 用途与归类

填写项目名称、数据库密码、区域及网络选项。Onboarding → Project → DatabaseAndRegionForm。

## 布局顺序

标题 → 选择 → 字段 → 密码 → 提示 → 多选 → 动作

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 选择 | Organization / Region / Pricing Plan | 设置渠道、规则或筛选条件 | 每个条件有独立选择框 |
| 字段 | Name | 填写、查找或发送内容 | 字段标签紧贴输入框 |
| 密码 | Database Password | 设置账户密码 | 单行密码输入位于步骤说明后 |
| 提示 | IPv4 add-on availability | 读取补充说明或状态 | 提示独占一行并使用强调底色 |
| 多选 | Enable additional network option | 逐项确认或切换设置 | 复选框与文字逐行对齐 |
| 动作 | Cancel / Create New Project | 操作当前页面或进入下一步 | 按钮聚集在下方或内容末端 |

## 可复用细节

每个条件有独立选择框。字段标签紧贴输入框。单行密码输入位于步骤说明后。提示独占一行并使用强调底色。复选框与文字逐行对齐。按钮聚集在下方或内容末端。

## 待验证

HTML 使用静态表格、图表与示意数据。真实密钥、用户身份、地址、连接串和查询内容留空或使用文字占位。查询执行、写入和外部身份连接行为待验证。
