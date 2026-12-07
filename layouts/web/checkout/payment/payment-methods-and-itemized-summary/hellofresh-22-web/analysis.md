# 付款方式表单与订单明细

HelloFresh，web，截图 22。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/99f1c470-fe90-45a8-ab80-4d44af19135c.webp)

## 用途与归类

选择支付方式并核对费用、配送与协议。checkout → payment → payment-methods-and-itemized-summary。

## 布局顺序

左栏 → 左下 → 右栏

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 左栏 | Payment information、Credit Card、Card number、Expiration date、CVV、PayPal | 选择方式并录入 | 字段位于展开的付款选项内 |
| 左下 | 协议、Place order & select meals | 确认后下单 | 保障说明和勾选后 |
| 右栏 | Order summary、折扣与费用、Delivery summary | 审核订单 | 摘要在独立栏 |

## 可复用细节

95 切换到礼品卡订单摘要，沿用付款方式、协议和侧栏的组合。

## 待验证

实际配送、结账、账户保存与优惠结果需实机确认。
