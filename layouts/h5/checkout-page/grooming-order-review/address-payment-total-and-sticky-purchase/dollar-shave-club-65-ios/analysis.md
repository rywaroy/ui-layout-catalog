# 护理订单确认

Dollar Shave Club，iOS App，截图 65。H5 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/17b6c991-d0e6-4cae-8276-f918138c81e3.webp)

## 用途与归类

检查送达地址、付款方式与总额后提交购买。checkout-page → grooming-order-review → address-payment-total-and-sticky-purchase。

## 布局顺序

标题栏 → 信息 → 金额 → 底部

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 标题栏 | Review Order、Close | 确认或退出复核 | 独立于订单内容 |
| 信息 | Ships to、Bills to、Edit、礼品码入口 | 核对并更改配送付款 | 按区块排列 |
| 金额 | Subtotal、Discount、Shipping、Tax、Total 与接受条款提示 | 复核最终金额 | 在购买前出现 |
| 底部 | Purchase、锁标记 | 发起支付 | 固定主操作 |

## 可复用细节

66 是购买入口触发后的加载浮层。预览采用虚构订单。

## 待验证

截图以外的交互需要另行验证。
