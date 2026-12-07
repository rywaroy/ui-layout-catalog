# 付款方式、账单地址与下单摘要

Urban Outfitters，web，截图 76。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/d05bdd63-4021-4a22-8174-c48d4c1968ba.webp)

## 用途与归类

选择支付方式并在核对后提交订单。commerce → checkout → payment-method-form-with-billing-and-order-summary。

## 布局顺序

顶部 → 左栏 → 右栏

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 顶部 | 结账三步进度 | 定位付款 | 与前序步骤共用 |
| 左栏 | Contact Information、Payment Method、Credit Card、PayPal、Billing Address | 确认联系及账单信息并付款 | 支付方式选择之后展开对应表单 |
| 右栏 | Order Summary、Place Order | 核对费用或下单 | 独立侧栏固定主要操作 |

## 可复用细节

原图显示卡号校验状态，HTML 使用空白示意字段。

## 待验证

价格、结账、库存与会员资格需在产品中核实。
