# 结账分区与底部费用汇总

Mucho，iOS App，截图 84。H5 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/e82eb3a8-eb5f-4e77-a3f8-55b476f5d02d.webp)

## 用途与归类

确认配送、时段、支付方式后提交订单。commerce → checkout → delivery-timing-payment-and-cost-bar。

## 布局顺序

顶部 → 主体 → 底部

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 顶部 | 返回、Checkout | 确认结账阶段 | 窄标题行 |
| 主体 | Deliver To、Change、Say When、Payment、Pay with Card、Apple Pay、Add Voucher | 核对下单参数 | 三个主要块依纵向排列 |
| 底部 | Ingredients、Delivery Fee、Service Fee、Place Order | 核对费用并下单 | 费用并排，按钮通栏 |

## 可复用细节

区块按截图中的阅读方向排列。

## 待验证

固定、返回和提交行为待在原应用验证。
