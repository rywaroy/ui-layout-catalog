# Departure Flight

Singapore Airlines iOS，iOS App，截图 51。H5 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/0ae2a3a3-7125-440d-b98a-8fa7f9e8597b.webp)

## 用途与归类

在票价等级下比较去程航班和价格。Booking → Flights → OutboundFareTypesAndFlightCards。

## 布局顺序

标题 → 航线 → 标签 → 班次 → 按钮

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 航线 | SIN / TYO | 确认出发与到达机场 | 两地代码及方向图标水平对齐 |
| 标签 | Economy Lite / Economy Value / Economy Standard | 切换当前视图 | 并排显示列表和地图选项 |
| 班次 | 11:05,19:15 / 22:10,06:30 | 比较起降时刻 | 起飞与到达时间分列显示 |
| 按钮 | Compare fare types | 打开对应操作 | 动作以按钮呈现 |

## 可复用细节

两地代码及方向图标水平对齐。并排显示列表和地图选项。起飞与到达时间分列显示。动作以按钮呈现。

## 待验证

航班时刻、票价、地图、海报与座位状态为静态展示示意，旅客、会员号、预订编号和付款字段留空。
