# 限价兑换表单

Uniswap，web，截图 0。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/9c1b06ba-041c-40aa-895f-cb06a9880e9f.webp)

## 用途与归类

录入目标价格、双方金额及订单期限。form → trade → limit-amounts-and-expiry。

## 布局顺序

顶部 → 报价区 → 资产区 → 期限和操作

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 顶部 | Swap、Limit、Send、Buy | 选择交易类型 | 卡片前 |
| 报价区 | When 1 WETH is worth、USDC、Market、百分比 | 指定限价 | 金额卡上方 |
| 资产区 | Sell、Buy、余额、WETH、USDC | 核对双方金额和资产 | 上下堆叠 |
| 期限和操作 | Expiry、1 day、1 week、1 month、1 year、Confirm、风险提示 | 设置期限并复核 | 按钮后有说明 |

## 可复用细节

序号 39 的金额为空，仍保留限价、资产和期限三组。

## 待验证

截图外的交易、链上数据和钱包联动待验证。
