# 结账复核与优惠码

Dollar Shave Club，web，截图 68。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/29d9bfe1-1550-4194-8083-4c5d004587bf.webp)

## 用途与归类

核对折扣、配送、税费和总额后完成订单。checkout → review → coupon-and-order-totals。

## 布局顺序

上方 → 价格 → 底部

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 上方 | Order Summary、Have a coupon code、Apply | 应用优惠 | 在金额明细之前 |
| 价格 | Subtotal、Shipping Discount、Shipping & Handling、Tax、Balance | 核对最终费用 | 键值对齐 |
| 底部 | Complete Order、保证说明和支付标志 | 提交订单 | 确认按钮后接信任信息 |

## 可复用细节

与购物车摘要不同，复核区增加了优惠输入与正式提交。

## 待验证

截图外的订单、账户及表单提交行为待验证。
