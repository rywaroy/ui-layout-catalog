# 公共交通行程详情

Google Maps Web，web，截图 228。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/67c26acf-9dc9-4a7b-af6a-dd67d3fcc050.webp)

## 用途与归类

查阅步行、站点、乘车和换乘顺序。出行 → 公共交通详情 → 分段时间线和地图。

## 布局顺序

侧栏 → 摘要 → 快捷 → 列表 → 地图

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 侧栏 | Transit itinerary | 截图可见 | 独立于主画布，可纵向阅读 |
| 摘要 | Departure / Arrival / Total duration | 截图可见 | 在所属栏内随区块纵向排列 |
| 快捷 | Share / Save event | 可选入口 | 在所属栏内随区块纵向排列 |
| 列表 | Walk / Board / Stops / Arrival | 截图可见 | 在所属栏内随区块纵向排列 |
| 地图 | Transit route | 截图可见 | 主画布在侧栏旁，可容纳多个地图标记 |

## 可复用细节

主画布持续显示，左栏集中承载当前任务的输入和记录。

## 待验证

HTML 使用静态地图占位。实时数据、筛选行为和外部跳转待验证。
