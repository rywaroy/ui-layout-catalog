# Booking confirmed

OpenTable iOS，iOS App，截图 120。H5 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/2595d457-ae9a-4cde-9c39-088f3ec880f1.webp)

## 用途与归类

查看订位状态并管理餐厅预约。reservations。

## 布局顺序

标题 → 卡片 → 链接 → 快捷 → 图卡 → 文本框 → 快捷 → 地图 → 链接 → 导航

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 卡片 | Restaurant / Confirmed / Party size / Date and time | 截图可见内容 | 相关说明、数值和入口用同一边界归组 |
| 链接 | Manage booking | 显示操作入口，点击结果待验证 | 次要动作与主内容分开显示 |
| 快捷 | Browse menu / Get directions | 显示操作入口，点击结果待验证 | 同一任务内的相关入口共用一行 |
| 图卡 | Restaurant photos | 截图可见内容 | 两列图片各自带有选项名称，便于比较典型状态 |
| 文本框 | Special request | 截图可见内容 | 多行字段独立成块 |
| 快捷 | Occasion tags | 显示操作入口，点击结果待验证 | 同一任务内的相关入口共用一行 |
| 地图 | Restaurant address | 截图可见内容 | 位置标记位于地图区域，搜索与列表相邻 |
| 链接 | Cancel booking | 显示操作入口，点击结果待验证 | 次要动作与主内容分开显示 |
| 导航 | Home / Search / Saved / Bookings / Updates | 显示操作入口，点击结果待验证 | 全局目的地排列在页面底部 |

## 可复用细节

相关说明、数值和入口用同一边界归组。次要动作与主内容分开显示。同一任务内的相关入口共用一行。两列图片各自带有选项名称，便于比较典型状态。多行字段独立成块。位置标记位于地图区域，搜索与列表相邻。全局目的地排列在页面底部。

## 待验证

HTML 使用示意餐厅照片、地址、联系方式、账单和付款字段。订位、取餐、支付与保存设置等交互待验证。
