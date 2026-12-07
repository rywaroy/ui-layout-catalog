# 提现明细与收款账户复核

Upside，iOS App，截图 40。H5 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/6402705c-f9a4-444a-96d2-5900ab8f17a9.webp)

## 用途与归类

确认费用、净额及收款账户后发起提现。checkout → cashout → fees-and-destination-review。

## 布局顺序

顶部 → 金额卡 → 到账区

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 顶部 | Summary、返回 | 定位复核 | 金额前 |
| 金额卡 | Amount、Fee、Cash out amount | 比较原金额和净额 | 费用夹在两者之间 |
| 到账区 | Deliver to、银行名称、时间说明、Cash out | 核对去向并提交 | 去向独立卡、提交在底部 |

## 可复用细节

将手续费与预计实收清楚分列。

## 待验证

截图外的定位、交易和账户提交待验证。
