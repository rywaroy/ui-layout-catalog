# View how payment methods appear to customers

Stripe Web，web，截图 533。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/4190917f-b0b4-4bf6-bc4f-93077da08d1e.webp)

## 用途与归类

通过付款场景选择对照已显示的方法列表。Settings → Payments → MethodPreviewAndList。

## 布局顺序

标题 → 左·目录 → 中·选择 → 中·字段 → 右·列表

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 左·目录 | Settings / Payments / Reporting | 从同组条目查找管理入口 | 各条目逐行排列 |
| 中·选择 | Customer country / Currency | 设置渠道、规则或筛选条件 | 每个条件有独立选择框 |
| 中·字段 | Transaction amount | 填写、查找或发送内容 | 字段标签紧贴输入框 |
| 右·列表 | Cards / Wallets / Bank redirects | 按条目定位内容或选择渠道 | 相关条目逐行堆叠 |

## 可复用细节

各条目逐行排列。每个条件有独立选择框。字段标签紧贴输入框。相关条目逐行堆叠。

## 待验证

HTML 使用静态表格、图表和预览。标识、账号、身份、卡号与端点使用空白或文字占位，编程区仅展示静态结构。实际付款、账户配置和回调行为待验证。
