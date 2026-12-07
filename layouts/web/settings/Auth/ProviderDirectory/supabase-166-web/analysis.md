# Auth Providers

Supabase Web，web，截图 166。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/4f471f1d-d277-4027-921f-78cb42a94d8e.webp)

## 用途与归类

从提供方列表查阅各登录方式的启用状态。Settings → Auth → ProviderDirectory。

## 布局顺序

标题 → 左·目录 → 右·表格 → 右·列表

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 左·目录 | Users / Policies / Providers / Email Templates / URL Configuration | 从同组条目查找管理入口 | 各条目逐行排列 |
| 右·表格 | Providers,Provider,Status | 横向比较记录字段 | 表头与相应数据列对齐 |
| 右·列表 | Email / Phone / Apple / Azure / GitHub / Google | 按条目定位内容或选择渠道 | 相关条目逐行堆叠 |

## 可复用细节

各条目逐行排列。表头与相应数据列对齐。相关条目逐行堆叠。

## 待验证

HTML 使用静态表格、图表与示意数据。真实密钥、用户身份、地址、连接串和查询内容留空或使用文字占位。查询执行、写入和外部身份连接行为待验证。
