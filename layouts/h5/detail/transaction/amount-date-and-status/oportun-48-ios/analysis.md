# 单笔交易金额、时间与状态

Oportun，iOS App，截图 48。H5 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/489c83ca-e3f9-47c6-ae19-6e5303104b1b.webp)

## 用途与归类

核对交易来源、金额和待办状态。detail → transaction → amount-date-and-status。

## 布局顺序

页首 → 交易摘要

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 页首 | Transaction、返回 | 定位交易 | 顶部 |
| 交易摘要 | Transfer from Checking、发生时间、$1.00、Status、Pending | 确认交易详情 | 金额突出，状态在下 |

## 可复用细节

交易详情集中在首段，页面其余区域留白。

## 待验证

真实资金、协议提交、账户与设备授权结果需通过实机确认。
