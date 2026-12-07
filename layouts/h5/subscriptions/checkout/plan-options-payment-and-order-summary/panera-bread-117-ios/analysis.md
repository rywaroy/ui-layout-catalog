# Subscription Checkout

Panera Bread iOS，iOS App，截图 117。H5 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/4f72bbff-addb-4b1f-90ec-27caa8b1b847.webp)

## 用途与归类

核对所选订阅方案、支付方式和账单。subscriptions。

## 布局顺序

标题 → 单选 → 卡片 → 列表 → 引文 → 按钮

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 单选 | Monthly Plan / Annual Plan | 截图可见区块 | 可选值分行显示，通过标记识别当前值 |
| 卡片 | Payment Method / Change Promo Code | 截图可见区块 | 相关说明、数值和入口用同一边界归组 |
| 列表 | Subtotal / Discount / Tax / Total | 截图可见区块 | 相邻行共享对齐线 |
| 引文 | Subscription terms | 截图可见区块 | 正文独立成块，可容纳多行段落 |
| 按钮 | Subscribe | 操作入口，点击结果待验证 | 主要入口在内容列内横向展开 |

## 可复用细节

可选值分行显示，通过标记识别当前值。相关说明、数值和入口用同一边界归组。相邻行共享对齐线。正文独立成块，可容纳多行段落。主要入口在内容列内横向展开。

## 待验证

HTML 使用通用样式，账户资料、图片、门店和订单金额采用占位，点餐、结账、定位和订阅行为待验证。
