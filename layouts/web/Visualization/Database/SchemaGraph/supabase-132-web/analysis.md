# Schema Visualizer

Supabase Web，web，截图 132。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/19c6b8ce-8dec-4d83-b830-f7dc930cf82d.webp)

## 用途与归类

浏览同一画布里的表结构及字段。Visualization → Database → SchemaGraph。

## 布局顺序

标题 → 左·目录 → 右·选择 → 右·实体图

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 左·目录 | Tables / Schema Visualizer / Triggers / Functions | 从同组条目查找管理入口 | 各条目逐行排列 |
| 右·选择 | Schema | 设置渠道、规则或筛选条件 | 每个条件有独立选择框 |
| 右·实体图 | Sample table / Reference table | 在同一画布检查表及字段 | 表卡分布在网格画布内，每张卡片按行列出字段 |

## 可复用细节

各条目逐行排列。每个条件有独立选择框。表卡分布在网格画布内，每张卡片按行列出字段。

## 待验证

HTML 使用静态表格、图表与示意数据。真实密钥、用户身份、地址、连接串和查询内容留空或使用文字占位。查询执行、写入和外部身份连接行为待验证。
