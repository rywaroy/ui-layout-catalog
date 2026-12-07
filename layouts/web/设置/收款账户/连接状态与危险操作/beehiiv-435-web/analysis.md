# Stripe Payment Account

beehiiv Web，web，截图 435。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/64b28450-14ed-461e-834a-0f4cc7fb99b6.webp)

## 用途与归类

检查收款连接并管理账户。设置 → 收款账户 → 连接状态与危险操作。

## 布局顺序

左侧用于分类切换，右侧内容在同一标题下沿纵向排布。 主要区块为导航（Publication）、摘要（Connected Account Type）。

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 导航 | Publication、Integrations、Payment Accounts、Billing | 切换可见栏目 | 栏目入口与当前内容分区 |
| 摘要 | Connected Account Type、Account Transfer Status、Continue Onboarding | 阅读状态或说明 | 独立容器划开摘要与操作 |
| 按钮 | Continue Onboarding、Delete Stripe Account | 可见入口 | 同一组操作沿共同边线排列 |

## 可复用细节

分类与设置内容的区块关系见上表。页面优先呈现Publication，随后可定位到Continue Onboarding。

## 待验证

截图范围之外的导航、保存反馈及窄屏行为待验证。HTML 中的指标和媒体使用占位。
