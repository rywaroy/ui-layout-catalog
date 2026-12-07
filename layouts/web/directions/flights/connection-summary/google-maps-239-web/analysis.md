# 跨洲航班路线

Google Maps Web，web，截图 239。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/19ff22ac-5683-47a4-a12c-860fbd23657d.webp)

## 用途与归类

查看大致飞行路线及外部航班查询入口。出行 → 飞行 → 航线与外部结果入口。

## 布局顺序

侧栏 → 字段 → 摘要 → 快捷 → 地图

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 侧栏 | Flight directions | 截图可见 | 独立于主画布，可纵向阅读 |
| 字段 | Origin / Destination | 截图可见 | 在所属栏内随区块纵向排列 |
| 摘要 | Flight route / Estimated time | 截图可见 | 在所属栏内随区块纵向排列 |
| 快捷 | See results on Google Flights | 可选入口 | 在所属栏内随区块纵向排列 |
| 地图 | Flight arc | 截图可见 | 主画布在侧栏旁，可容纳多个地图标记 |

## 可复用细节

主画布持续显示，左栏集中承载当前任务的输入和记录。

## 待验证

HTML 使用静态地图占位。实时数据、筛选行为和外部跳转待验证。
