# 即时兑换与费用摘要

Uniswap，web，截图 34。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/e6290077-415a-4d82-9740-945de92b1639.webp)

## 用途与归类

输入兑换双方金额并查看报价和成本。form → trade → swap-amounts-and-fees。

## 布局顺序

顶部 → 金额区 → 状态与费用

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 顶部 | Swap、Limit、Send、Buy、设置 | 管理交易模式 | 独立标签 |
| 金额区 | Sell、Buy、ETH、余额 | 填写双方数量 | 上下两张卡，反转在中间 |
| 状态与费用 | Insufficient ETH、价格比例、Network cost、Order routing | 查看阻止原因与费用 | 紧跟提交区 |

## 可复用细节

序号 9、11、15、24、32 是选择、填值、网络提示或费用收合状态。

## 待验证

截图外的交易、链上数据和钱包联动待验证。
