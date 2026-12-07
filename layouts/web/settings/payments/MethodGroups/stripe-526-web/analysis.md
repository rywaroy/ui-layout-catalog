# Payment methods

Stripe Web，web，截图 526。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/27c80982-20ed-4fec-b171-bdfbcbfda857.webp)

## 用途与归类

按卡和钱包分组检查已启用支付方式。Settings → Payments → MethodGroups。

## 布局顺序

标题 → 左·目录 → 右·导航 → 右·列表 → 右·多选

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 左·目录 | Settings / Payments / Reporting | 从同组条目查找管理入口 | 各条目逐行排列 |
| 右·导航 | Checkout and Payment Links / Payment methods / Payment method domains / Adaptive Pricing | 切换模块 | 导航标签集中排列 |
| 右·列表 | Cards / Wallets | 按条目定位内容或选择渠道 | 相关条目逐行堆叠 |
| 右·多选 | Cards / Apple Pay / Google Pay / Link | 逐项确认或切换设置 | 复选框与文字逐行对齐 |

## 可复用细节

各条目逐行排列。导航标签集中排列。相关条目逐行堆叠。复选框与文字逐行对齐。

## 待验证

HTML 使用静态表格、图表和预览。标识、账号、身份、卡号与端点使用空白或文字占位，编程区仅展示静态结构。实际付款、账户配置和回调行为待验证。
