# Cross Margin

Binance Web，web，截图 4。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/964d171e-b783-4a5c-9a48-52171fa74844.webp)

## 用途与归类

查看杠杆余额、风险级别和币种余额。账户 → 杠杆余额 → 风险摘要与资产表。

## 布局顺序

左侧保持账户导航，主体按标题、余额或设置、明细的顺序展开。 画面包括指标（Total Balance）、筛选（Funds）、表格（Coin）。

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 指标 | Total Balance、Margin Level、Total Debt、Collateral Value | 对比汇总数字 | 采用等高指标卡 |
| 筛选 | Funds、Positions、Hide Small Balances | 缩小当前集合 | 控件出现在结果上方 |
| 表格 | Coin、Total Balance、Available Balance、Borrowed、Actions | 扫描字段和记录 | 表头与数据列保持对应 |
| 按钮 | Borrow、Repay、Transfer | 可见入口 | 同一组操作沿共同边线排列 |

## 可复用细节

账户导航与主体内容中，Total Balance提供本页定位，Borrow位于对应内容区。采用等高指标卡。控件出现在结果上方。表头与数据列保持对应。

## 待验证

截图仅支持可见布局。HTML 使用示例行情、身份字段、图表和不可扫描的码图占位。后续交易、保存和反馈行为待验证。
