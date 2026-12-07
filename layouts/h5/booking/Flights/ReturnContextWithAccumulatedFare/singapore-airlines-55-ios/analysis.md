# Return Flight

Singapore Airlines iOS，iOS App，截图 55。H5 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/ead7f562-043b-4a30-89a7-173e9c152b4f.webp)

## 用途与归类

对照已选去程费用和返程班次。Booking → Flights → ReturnContextWithAccumulatedFare。

## 布局顺序

标题 → 指标 → 航线 → 标签 → 班次

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 指标 | Total fare | 读取关键数值 | 关键值加粗显示在主内容附近 |
| 航线 | TYO / SIN | 确认出发与到达机场 | 两地代码及方向图标水平对齐 |
| 标签 | Economy Lite / Economy Value / Economy Standard | 切换当前视图 | 并排显示列表和地图选项 |
| 班次 | 19:00,01:15 / 00:40,06:40 | 比较起降时刻 | 起飞与到达时间分列显示 |

## 可复用细节

关键值加粗显示在主内容附近。两地代码及方向图标水平对齐。并排显示列表和地图选项。起飞与到达时间分列显示。

## 待验证

航班时刻、票价、地图、海报与座位状态为静态展示示意，旅客、会员号、预订编号和付款字段留空。
