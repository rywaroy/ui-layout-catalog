# Wallet

beehiiv Web，web，截图 381。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/e849d859-e683-4b9a-ae5c-6bb61b1847cf.webp)

## 用途与归类

查看账户余额和近期交易活动。仪表盘 → 钱包 → 余额与活动栏。

## 布局顺序

导航旁展开详情区，摘要与主体内容并排。 主要区块为指标（Available Balance）、摘要（Last 30 Days）。

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 指标 | Available Balance、Pending Balance | 对比汇总数字 | 采用等高指标卡 |
| 摘要 | Last 30 Days、Activity | 阅读状态或说明 | 独立容器划开摘要与操作 |
| 按钮 | Withdraw Earnings | 可见入口 | 同一组操作沿共同边线排列 |

## 可复用细节

主详情与侧栏的区块关系见上表。页面优先呈现Available Balance，随后可定位到Withdraw Earnings。

## 待验证

截图范围之外的导航、保存反馈及窄屏行为待验证。HTML 中的指标和媒体使用占位。
