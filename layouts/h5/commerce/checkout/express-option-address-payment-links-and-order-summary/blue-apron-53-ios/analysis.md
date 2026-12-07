# 配送支付入口与费用小结

Blue Apron，iOS App，截图 53。H5 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/6bf32d42-6980-4400-a5a8-2425faa39ea6.webp)

## 用途与归类

选择快速付款或分别完善配送和付款。commerce → checkout → express-option-address-payment-links-and-order-summary。

## 布局顺序

上部 → 主体 → 下部

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 上部 | Step 4 of 4、Delivery & payment、扣费说明 | 识别结账节点 | 顶部先提示付款时间 |
| 主体 | Express checkout、Apple Pay、Add Shipping Address、Add Payment Method、Add delivery instructions | 选择支付方式及补充资料 | 快速支付卡独立放在录入入口之前 |
| 下部 | Order Summary、Plan Subtotal、Shipping、First order total | 核对价格 | 名值行对齐 |

## 可复用细节

支付及地址在该页上进入后续表单。

## 待验证

截图之外的提交、付费、配送和滚动行为待验证。
