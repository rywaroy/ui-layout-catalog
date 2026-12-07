# 支付方式：卡片和外部渠道与摘要

WeTransfer，web，截图 23。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/b91a25d4-c649-487a-8377-b09c81c03d11.webp)

## 用途与归类

选择支付渠道并核对所在订单。checkout → payment → card-or-provider-with-order-summary。

## 布局顺序

左侧 → 右侧

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 左侧 | Payment、Card、Cardholder、MM/YY、CVC、PayPal | 选支付并录入 | 所选方式展开子字段 |
| 右侧 | Plan、Order summary、Total | 核对方案及费用 | 独立摘要卡与输入并列 |

## 可复用细节

与地址步骤共用订单摘要，支付方法在左独立成组。

## 待验证

截图之外的上传、外链、支付与确认行为待验证。预览使用示例内容。
