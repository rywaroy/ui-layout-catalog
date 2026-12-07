# Database tables

Supabase Web，web，截图 129。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/68d68176-1f36-4510-9aa6-b42e9da0f09d.webp)

## 用途与归类

在数据库模块按模式筛查表和结构摘要。Management → Database → SchemaAndTableList。

## 布局顺序

标题 → 左·目录 → 右·选择 → 右·字段 → 右·表格 → 右·动作

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 左·目录 | Tables / Schema Visualizer / Triggers / Functions / Extensions / Roles | 从同组条目查找管理入口 | 各条目逐行排列 |
| 右·选择 | Schema | 设置渠道、规则或筛选条件 | 每个条件有独立选择框 |
| 右·字段 | Search tables | 填写、查找或发送内容 | 字段标签紧贴输入框 |
| 右·表格 | Tables,Name,Description,Rows,Size,Actions | 横向比较记录字段 | 表头与相应数据列对齐 |
| 右·动作 | New table | 操作当前页面或进入下一步 | 按钮聚集在下方或内容末端 |

## 可复用细节

各条目逐行排列。每个条件有独立选择框。字段标签紧贴输入框。表头与相应数据列对齐。按钮聚集在下方或内容末端。

## 待验证

HTML 使用静态表格、图表与示意数据。真实密钥、用户身份、地址、连接串和查询内容留空或使用文字占位。查询执行、写入和外部身份连接行为待验证。
