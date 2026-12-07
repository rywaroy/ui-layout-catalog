# Seat selection

Singapore Airlines iOS，iOS App，截图 62。H5 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/be22255d-db5c-4a35-bf30-69695f887790.webp)

## 用途与归类

对照舱位图图例选择座位并继续下一航段。Booking → Seats → LegendCabinGridAndNextLeg。

## 布局顺序

标题 → 航线 → 提示 → 标签 → 座舱 → 底栏

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 航线 | SIN / NRT | 确认出发与到达机场 | 两地代码及方向图标水平对齐 |
| 提示 | Summary / 1 passenger | 识别当前操作对应的信息 | 以浅色条与主要内容区分 |
| 标签 | Extra Legroom / Forward Zone / Standard Seat | 切换当前视图 | 并排显示列表和地图选项 |
| 座舱 | A / B / C / D / E / F | 识别座位与过道的位置 | 座位编号按列排布，中部留过道 |
| 底栏 | Next Flight | 推进当前任务 | 主要按钮在末端独占一行 |

## 可复用细节

两地代码及方向图标水平对齐。以浅色条与主要内容区分。并排显示列表和地图选项。座位编号按列排布，中部留过道。主要按钮在末端独占一行。

## 待验证

航班时刻、票价、地图、海报与座位状态为静态展示示意，旅客、会员号、预订编号和付款字段留空。
