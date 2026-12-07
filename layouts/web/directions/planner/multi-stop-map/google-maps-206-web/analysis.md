# 多站驾车路线

Google Maps Web，web，截图 206。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/06f3b938-ac79-40a2-9044-ce172bfe2371.webp)

## 用途与归类

排列多个经停点并对照路线。出行 → 规划 → 可排序站点与路线地图。

## 布局顺序

侧栏 → 标签 → 字段 → 快捷 → 摘要 → 地图

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 侧栏 | Route planner | 截图可见 | 独立于主画布，可纵向阅读 |
| 标签 | Travel modes | 可选入口 | 在所属栏内随区块纵向排列 |
| 字段 | Start / Stops / Destination | 截图可见 | 在所属栏内随区块纵向排列 |
| 快捷 | Add destination / Options / Send directions | 可选入口 | 在所属栏内随区块纵向排列 |
| 摘要 | Duration / Distance | 截图可见 | 在所属栏内随区块纵向排列 |
| 地图 | Route lines | 截图可见 | 主画布在侧栏旁，可容纳多个地图标记 |

## 可复用细节

主画布持续显示，左栏集中承载当前任务的输入和记录。

## 待验证

HTML 使用静态地图占位。实时数据、筛选行为和外部跳转待验证。
