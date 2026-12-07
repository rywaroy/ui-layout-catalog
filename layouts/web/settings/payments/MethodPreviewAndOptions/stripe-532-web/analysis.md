# Review payment methods

Stripe Web，web，截图 532。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/4dc368df-4691-4bd8-9f9d-2edc5e435552.webp)

## 用途与归类

对照买家支付预览并调节显示条件。Settings → Payments → MethodPreviewAndOptions。

## 布局顺序

标题 → 左·目录 → 中·选择 → 中·字段 → 中·多选 → 右·界面预览

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 左·目录 | Settings / Payments / Reporting | 从同组条目查找管理入口 | 各条目逐行排列 |
| 中·选择 | Customer country / Currency | 设置渠道、规则或筛选条件 | 每个条件有独立选择框 |
| 中·字段 | Transaction amount | 填写、查找或发送内容 | 字段标签紧贴输入框 |
| 中·多选 | Show payment links / Allow alternative methods | 逐项确认或切换设置 | 复选框与文字逐行对齐 |
| 右·界面预览 | Checkout preview | 核对预览区域的内容 | 独立画幅保留预览与设置之间的对照关系 |

## 可复用细节

各条目逐行排列。每个条件有独立选择框。字段标签紧贴输入框。复选框与文字逐行对齐。独立画幅保留预览与设置之间的对照关系。

## 待验证

HTML 使用静态表格、图表和预览。标识、账号、身份、卡号与端点使用空白或文字占位，编程区仅展示静态结构。实际付款、账户配置和回调行为待验证。
