# API settings

Supabase Web，web，截图 312。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/3bfc6f62-ec3a-43be-bd56-46c010e11591.webp)

## 用途与归类

在项目地址、密钥和 JWT 分区定位复制入口。Settings → API → ProjectUrlAndKeyList。

## 布局顺序

标题 → 左·目录 → 右·字段 → 右·表格 → 右·密码 → 右·字段 → 右·选择 → 右·动作

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 左·目录 | General / Database / API / Auth / Storage / Billing | 从同组条目查找管理入口 | 各条目逐行排列 |
| 右·字段 | Project URL | 填写、查找或发送内容 | 字段标签紧贴输入框 |
| 右·表格 | Project API Keys,Key label,Value,Actions | 横向比较记录字段 | 表头与相应数据列对齐 |
| 右·密码 | JWT secret | 设置账户密码 | 单行密码输入位于步骤说明后 |
| 右·字段 | JWT expiry / Extra search path / Max rows | 填写、查找或发送内容 | 字段标签紧贴输入框 |
| 右·选择 | Exposed schemas | 设置渠道、规则或筛选条件 | 每个条件有独立选择框 |
| 右·动作 | Copy / Save | 操作当前页面或进入下一步 | 按钮聚集在下方或内容末端 |

## 可复用细节

各条目逐行排列。字段标签紧贴输入框。表头与相应数据列对齐。单行密码输入位于步骤说明后。每个条件有独立选择框。按钮聚集在下方或内容末端。

## 待验证

HTML 使用静态表格、图表与示意数据。真实密钥、用户身份、地址、连接串和查询内容留空或使用文字占位。查询执行、写入和外部身份连接行为待验证。
