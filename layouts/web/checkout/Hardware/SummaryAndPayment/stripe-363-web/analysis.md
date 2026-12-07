# Hardware checkout

Stripe Web，web，截图 363。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/5d1f48ce-6723-48e7-a202-78e236010792.webp)

## 用途与归类

核对商品及费用，并在右栏填写配送和付款项。Checkout → Hardware → SummaryAndPayment。

## 布局顺序

标题 → 左·票据 → 右·字段 → 右·选择 → 右·动作

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 左·票据 | Terminal hardware / Reader mount / Subtotal / Shipping / Tax / Total | 核对对外单据的内容 | 单据在独立纸张画幅内按阅读顺序编排 |
| 右·字段 | Delivery address / Card number / Expiry date / Security code / Country / ZIP | 填写、查找或发送内容 | 字段标签紧贴输入框 |
| 右·选择 | Shipping method | 设置渠道、规则或筛选条件 | 每个条件有独立选择框 |
| 右·动作 | Pay | 操作当前页面或进入下一步 | 按钮聚集在下方或内容末端 |

## 可复用细节

单据在独立纸张画幅内按阅读顺序编排。字段标签紧贴输入框。每个条件有独立选择框。按钮聚集在下方或内容末端。

## 待验证

HTML 使用静态表格、图表和预览。标识、账号、身份、卡号与端点使用空白或文字占位，编程区仅展示静态结构。实际付款、账户配置和回调行为待验证。
