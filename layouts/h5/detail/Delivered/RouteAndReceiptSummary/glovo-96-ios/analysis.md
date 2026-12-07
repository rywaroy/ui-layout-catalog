# Delivery receipt

Glovo iOS，iOS App，截图 96。H5 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/92dcaa4b-c088-4bc6-8b82-1a8013dfac10.webp)

## 用途与归类

核对配送路径、订单合计及复购入口。Detail → Delivered → RouteAndReceiptSummary。

## 布局顺序

标题 → 菜行 → 时间线 → 账单 → 底栏

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 菜行 | Order item,11.30 € | 比较餐点与价格 | 菜名和价格在左，缩略图在右 |
| 时间线 | Pickup point / Drop-off point | 按分钟浏览比赛事件 | 事件卡片沿时间顺序堆叠 |
| 账单 | Prime Delivery / Products / Total | 核对费用分项 | 费用名居左，金额区居右，最后一行突出总计 |
| 底栏 | Reorder | 推进当前任务 | 主要按钮在末端独占一行 |

## 可复用细节

菜名和价格在左，缩略图在右。事件卡片沿时间顺序堆叠。费用名居左，金额区居右，最后一行突出总计。主要按钮在末端独占一行。

## 待验证

商品照片、地图、插图与费用使用静态示意，地址、手机号、付款资料和短信验证码留空。
