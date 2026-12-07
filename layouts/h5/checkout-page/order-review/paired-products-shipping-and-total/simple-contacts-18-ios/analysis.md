# 订单确认

Simple Contacts，iOS App，截图 18。H5 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/3b857e09-8d83-465f-81d4-1d3c205a75ca.webp)

## 用途与归类

核对商品数量、配送和总额并提交结算。结算页 → 订单确认 → 双品摘要、配送与费用汇总。

## 布局顺序

应用顶栏 → 两列商品与数量 → 配送方式 → 费用及总额 → 底部结算

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 商品区 | Right Eye、Left Eye、商品图及 2 Boxes | 两侧可独立修改数量 | 使用等宽双列 |
| 配送区 | Free Standard、Second Day、Overnight | 标准配送高亮并有对勾 | 纵向排列，时效及价格同一行 |
| 费用区 | Subtotal、Exam Fee、Promo Code、Shipping、Total、Checkout | 费用信息、优惠输入、结算 | 金额右对齐，总额另起分隔行 |

## 可复用细节

订单项、配送和费用各使用适合其内容的对齐方式。预览金额为示例。

## 待验证

库存与配送变化后的重算及优惠输入方式待验证。
