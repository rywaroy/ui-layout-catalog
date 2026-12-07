# Edit invoice · Delivery

Stripe Web，web，截图 102。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/00ab8c4e-5437-4d44-ac4c-6c83c4a348c9.webp)

## 用途与归类

在票据预览旁调节发送方式、品牌和附加字段。Editor → Invoices → DeliveryAndBranding。

## 布局顺序

标题 → 左·选择 → 左·多选 → 左·目录 → 右·导航 → 右·票据

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 左·选择 | Delivery method | 设置渠道、规则或筛选条件 | 每个条件有独立选择框 |
| 左·多选 | Include PDF / Memo / Footer / Custom fields / Tax ID | 逐项确认或切换设置 | 复选框与文字逐行对齐 |
| 左·目录 | Branding / Additional options | 从同组条目查找管理入口 | 各条目逐行排列 |
| 右·导航 | Invoice PDF / Email / Hosted Invoice Page | 切换模块 | 导航标签集中排列 |
| 右·票据 | Invoice / Business details / Line items / Amount due | 核对对外单据的内容 | 单据在独立纸张画幅内按阅读顺序编排 |

## 可复用细节

每个条件有独立选择框。复选框与文字逐行对齐。各条目逐行排列。导航标签集中排列。单据在独立纸张画幅内按阅读顺序编排。

## 待验证

HTML 使用静态表格、图表和预览。标识、账号、身份、卡号与端点使用空白或文字占位，编程区仅展示静态结构。实际付款、账户配置和回调行为待验证。
