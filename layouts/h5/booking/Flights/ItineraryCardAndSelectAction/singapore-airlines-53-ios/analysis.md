# Flight Details

Singapore Airlines iOS，iOS App，截图 53。H5 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/2bb8b7b6-a805-45c9-8ee4-8e7bfe9a3ebf.webp)

## 用途与归类

核对航段时刻、座舱与机场信息。Booking → Flights → ItineraryCardAndSelectAction。

## 布局顺序

标题 → 提示 → 班次 → 对照 → 底栏

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 提示 | Singapore to Tokyo / Total travel time | 识别当前操作对应的信息 | 以浅色条与主要内容区分 |
| 班次 | 09:25,17:30 | 比较起降时刻 | 起飞与到达时间分列显示 |
| 对照 | Aircraft / Departure terminal / Arrival terminal | 比较权益或状态 | 标签与相应值逐条左右对齐 |
| 底栏 | Select this flight | 推进当前任务 | 主要按钮在末端独占一行 |

## 可复用细节

以浅色条与主要内容区分。起飞与到达时间分列显示。标签与相应值逐条左右对齐。主要按钮在末端独占一行。

## 待验证

航班时刻、票价、地图、海报与座位状态为静态展示示意，旅客、会员号、预订编号和付款字段留空。
