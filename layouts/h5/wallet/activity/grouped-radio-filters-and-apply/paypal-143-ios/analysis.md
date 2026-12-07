# Filter activity

PayPal iOS，iOS App，截图 143。H5 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/486988cf-6e58-4faa-b62c-07f7877dd3ac.webp)

## 用途与归类

按交易类型、方向和日期过滤。wallet。

## 布局顺序

标题 → 单选 → 单选 → 单选 → 按钮

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 单选 | All transactions / Reported transactions | 截图可见区块 | 可选值分行显示，通过标记识别当前值 |
| 单选 | All transactions / Money in / Money out | 截图可见区块 | 可选值分行显示，通过标记识别当前值 |
| 单选 | All transactions / Past 90 days / June / 2022 / 2023 | 截图可见区块 | 可选值分行显示，通过标记识别当前值 |
| 按钮 | Apply Filters | 操作入口，点击结果待验证 | 主要入口在内容列内横向展开 |

## 可复用细节

可选值分行显示，通过标记识别当前值。主要入口在内容列内横向展开。

## 待验证

HTML 使用通用样式，图片、交易、金额和账户信息采用占位。仅验证页面骨架，付款、退款、提交及账户操作待验证。
