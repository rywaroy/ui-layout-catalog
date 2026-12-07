# 结账收货地址与费用摘要

Depop，web，截图 47。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/b6fb77cf-cccd-4d43-a2b3-3a07a81836c5.webp)

## 用途与归类

录入收货地址，同时核对商品、运费及合计。commerce → checkout → shipping-address-and-fixed-order-cost-summary。

## 布局顺序

左栏 → 右栏 → 左栏下方

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 左栏 | Add new shipping address、收件人、国家、地址、电话、Save | 新增物流地址 | 长单列地址表单 |
| 右栏 | 卖家、商品缩略图、Subtotal、Shipping、Total to pay | 查看订单费用 | 金额右对齐，摘要独立成卡 |
| 左栏下方 | Payment type | 下一步选择支付 | 位于地址卡之后 |

## 可复用细节

右栏在填写地址时仍保留可核对的金额。

## 待验证

支付、价格、卖家权限与发布结果需在产品中核实。
