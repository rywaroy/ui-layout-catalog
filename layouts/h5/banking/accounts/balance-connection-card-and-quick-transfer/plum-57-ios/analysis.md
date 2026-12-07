# Linked bank account

Plum iOS，iOS App，截图 57。H5 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/fe529e75-419f-4f76-959f-9a8665aae414.webp)

## 用途与归类

核对外部账户余额及连接有效期。banking。

## 布局顺序

标题 → 金额 → 卡片 → 卡片 → 按钮 → 列表

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 金额 | Available balance | 截图可见区块 | 主要数值被放大并与说明分开 |
| 卡片 | Enable Quick Transfers | 截图可见区块 | 相关说明、数值和入口用同一边界归组 |
| 卡片 | Linked account / Linked days remaining | 截图可见区块 | 相关说明、数值和入口用同一边界归组 |
| 按钮 | Get me back to 90 days | 操作入口，点击结果待验证 | 主要入口在内容列内横向展开 |
| 列表 | Latest transactions | 截图可见区块 | 相邻行共享对齐线 |

## 可复用细节

主要数值被放大并与说明分开。相关说明、数值和入口用同一边界归组。主要入口在内容列内横向展开。相邻行共享对齐线。

## 待验证

HTML 使用通用样式，地址、身份、账户、交易和图表数据均采用占位。储蓄、投资、付款和授权行为待验证。
