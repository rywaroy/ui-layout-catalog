# 待执行订单详情

Revolut，桌面画面（队列来源标为 ios），截图 75。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/ae98b4d6-7f2c-4ba7-9240-cc63824c3035.webp)

## 用途与归类

查看提交结果、订单参数及取消入口。detail → order → status-and-cancel。

## 布局顺序

页首 → 状态 → 明细

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 页首 | −$1.99、Limit Buy、Moments ago、Cancel | 查看当前订单及取消 | 金额和动作在上方 |
| 状态 | Status、Pending | 核对当前进展 |  独立行 |
| 明细 | Shares、Limit price、Estimated total cost、Expiry | 阅读入单参数 | 位于状态之后 |

## 可复用细节

提交后的主任务是查看执行状态及管理已有订单。

## 待验证

截图外的联动和实际提交状态待验证。
