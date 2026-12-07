# Balances · Payouts

Stripe Web，web，截图 179。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/1044f56c-dac9-4805-9753-cf879d5efca9.webp)

## 用途与归类

查阅支付到银行账户的金额、状态和时间。Management → Balances → PayoutTable。

## 布局顺序

标题 → 左·目录 → 右·导航 → 右·筛选 → 右·表格 → 右·动作

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 左·目录 | Home / Balances / Transactions / Customers | 从同组条目查找管理入口 | 各条目逐行排列 |
| 右·导航 | Overview / All Activity / Payouts | 切换模块 | 导航标签集中排列 |
| 右·筛选 | Date / Amount / Status | 切换选项、视图或检查设备 | 行内控件集中排列 |
| 右·表格 | Payouts,Amount,Status,Destination,Arrives by | 横向比较记录字段 | 表头与相应数据列对齐 |
| 右·动作 | Export | 操作当前页面或进入下一步 | 按钮聚集在下方或内容末端 |

## 可复用细节

各条目逐行排列。导航标签集中排列。行内控件集中排列。表头与相应数据列对齐。按钮聚集在下方或内容末端。

## 待验证

HTML 使用静态表格、图表和预览。标识、账号、身份、卡号与端点使用空白或文字占位，编程区仅展示静态结构。实际付款、账户配置和回调行为待验证。
