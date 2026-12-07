# Trip Summary

Singapore Airlines iOS，iOS App，截图 58。H5 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/03831471-f844-4c02-8ed8-936a38b0b893.webp)

## 用途与归类

核对总价及随票权益并继续乘客资料。Booking → Review → TripSummaryAndFareConditions。

## 布局顺序

标题 → 指标 → 对照 → 正文 → 底栏

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 指标 | Total fare | 读取关键数值 | 关键值加粗显示在主内容附近 |
| 对照 | Upgrade with miles / Baggage / Seat selection / Cancellation / Booking change / No show | 比较权益或状态 | 标签与相应值逐条左右对齐 |
| 正文 | Full fare rules and conditions | 阅读说明 | 连续文本在窄栏纵向展开 |
| 底栏 | Add passenger details | 推进当前任务 | 主要按钮在末端独占一行 |

## 可复用细节

关键值加粗显示在主内容附近。标签与相应值逐条左右对齐。连续文本在窄栏纵向展开。主要按钮在末端独占一行。

## 待验证

航班时刻、票价、地图、海报与座位状态为静态展示示意，旅客、会员号、预订编号和付款字段留空。
