# Flight Status

Singapore Airlines iOS，iOS App，截图 124。H5 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/fdcc52bd-958b-4408-a6d4-910da154d775.webp)

## 用途与归类

对照计划与预计时刻确认延误。Status → Flights → DelayWithScheduledEstimatedTimes。

## 布局顺序

标题 → 提示 → 对照 → 航线 → 按钮

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 提示 | Delayed | 识别当前操作对应的信息 | 以浅色条与主要内容区分 |
| 对照 | Scheduled departure / Estimated departure / Scheduled arrival / Estimated arrival | 比较权益或状态 | 标签与相应值逐条左右对齐 |
| 航线 | SIN / HKG | 确认出发与到达机场 | 两地代码及方向图标水平对齐 |
| 按钮 | Follow | 打开对应操作 | 动作以按钮呈现 |

## 可复用细节

以浅色条与主要内容区分。标签与相应值逐条左右对齐。两地代码及方向图标水平对齐。动作以按钮呈现。

## 待验证

航班时刻、票价、地图、海报与座位状态为静态展示示意，旅客、会员号、预订编号和付款字段留空。
