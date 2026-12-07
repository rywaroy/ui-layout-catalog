# Failed invoice payments

Stripe Web，web，截图 395。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/f8bea7df-8ad2-49d6-9e74-a21f8d1c309e.webp)

## 用途与归类

按拒付原因查阅失败金额和比率。Analysis → Billing → FailureReasonsTable。

## 布局顺序

标题 → 左·目录 → 右·表格 → 右·列表 → 右·动作

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 左·目录 | Billing / Revenue recovery | 从同组条目查找管理入口 | 各条目逐行排列 |
| 右·表格 | Failed volume by decline reason,Reason,Failed Volume,Failed Payments,Rate | 横向比较记录字段 | 表头与相应数据列对齐 |
| 右·列表 | Download data / Failed invoices | 按条目定位内容或选择渠道 | 相关条目逐行堆叠 |
| 右·动作 | Download | 操作当前页面或进入下一步 | 按钮聚集在下方或内容末端 |

## 可复用细节

各条目逐行排列。表头与相应数据列对齐。相关条目逐行堆叠。按钮聚集在下方或内容末端。

## 待验证

HTML 使用静态表格、图表和预览。标识、账号、身份、卡号与端点使用空白或文字占位，编程区仅展示静态结构。实际付款、账户配置和回调行为待验证。
