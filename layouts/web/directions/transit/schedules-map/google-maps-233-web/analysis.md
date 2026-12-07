# 公共交通候选路线

Google Maps Web，web，截图 233。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/278022b6-ec67-41e3-bc8f-bcd4b07fd3ec.webp)

## 用途与归类

按出发时间对比公交方案。出行 → 公共交通 → 时刻和候选线路。

## 布局顺序

侧栏 → 字段 → 标签 → 列表 → 地图

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 侧栏 | Transit planner | 截图可见 | 独立于主画布，可纵向阅读 |
| 字段 | Start / Destination | 截图可见 | 在所属栏内随区块纵向排列 |
| 标签 | Arrive by / Date / Time / Options | 可选入口 | 在所属栏内随区块纵向排列 |
| 列表 | Transit lines / Transfers / Duration | 截图可见 | 在所属栏内随区块纵向排列 |
| 地图 | Transit alternatives | 截图可见 | 主画布在侧栏旁，可容纳多个地图标记 |

## 可复用细节

主画布持续显示，左栏集中承载当前任务的输入和记录。

## 待验证

HTML 使用静态地图占位。实时数据、筛选行为和外部跳转待验证。
