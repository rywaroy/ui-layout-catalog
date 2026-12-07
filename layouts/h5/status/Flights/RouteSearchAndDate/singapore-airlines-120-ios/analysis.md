# Flight Status

Singapore Airlines iOS，iOS App，截图 120。H5 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/a8bdbec7-1b98-4227-b6d6-2fbeab207f09.webp)

## 用途与归类

通过航线、出到港方向和日期查询航班。Status → Flights → RouteSearchAndDate。

## 布局顺序

标题 → 标签 → 航线 → 标签 → 字段 → 底栏 → 主导航

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 标签 | Route / Flight Number / Following | 切换当前视图 | 并排显示列表和地图选项 |
| 航线 | SIN / HKG | 确认出发与到达机场 | 两地代码及方向图标水平对齐 |
| 标签 | Departing / Arriving | 切换当前视图 | 并排显示列表和地图选项 |
| 字段 | Date | 填写资料 | 输入框沿纵轴排列 |
| 底栏 | Search | 推进当前任务 | 主要按钮在末端独占一行 |

## 可复用细节

并排显示列表和地图选项。两地代码及方向图标水平对齐。输入框沿纵轴排列。主要按钮在末端独占一行。

## 待验证

航班时刻、票价、地图、海报与座位状态为静态展示示意，旅客、会员号、预订编号和付款字段留空。
