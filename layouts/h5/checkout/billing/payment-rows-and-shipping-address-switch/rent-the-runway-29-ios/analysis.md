# 付款资料与账单地址复用开关

Rent the Runway，iOS App，截图 29。H5 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/e7f67cf2-6abe-4bfa-97d6-3bf62b31798d.webp)

## 用途与归类

填写卡片数据并决定是否使用同一地址。checkout → billing → payment-rows-and-shipping-address-switch。

## 布局顺序

卡片字段 → 地址控制 → 底部

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 卡片字段 | Name on Card、Card Number、Expires、CVV | 添加付款资料 | 四个字段逐行 |
| 地址控制 | Billing address is the same as shipping | 复用地址 | 开关右对齐，下方显示地址简述 |
| 底部 | Save and Continue | 进入订单确认 | 占满底部宽度 |

## 可复用细节

示例不写入卡号；复用地址开关跟在卡字段后。

## 待验证

截图以外的提交、库存与支付行为待验证。
