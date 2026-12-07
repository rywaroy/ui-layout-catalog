# 结账核对订单、付款与商品

Spring，iOS App，截图 58。H5 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/7f2a3e8f-68ed-4b7f-aa31-9177ac104c34.webp)

## 用途与归类

在安全结账中核对费用、支付方式与商品。checkout → review → order-summary-payment-and-merchant-items。

## 布局顺序

顶部 → 摘要 → 付款和商品

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 顶部 | Secure Checkout、Shipping、Payment、Review Order | 查看流程阶段 | 横向步骤条 |
| 摘要 | Subtotal、Promotions、Tax、Shipping、Total | 核对费用 | 分行列表 |
| 付款和商品 | Apple Pay、Change、品牌与预计送达、Buy with Apple Pay | 修改支付或提交 | 分区内容接固定动作 |

## 可复用细节

61 是同一审核页的向下滚动。

## 待验证

实际购物、支付、返现和账户保存结果需实机确认。
