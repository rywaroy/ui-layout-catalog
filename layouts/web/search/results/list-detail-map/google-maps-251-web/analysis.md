# Restaurants · 列表与选中详情

Google Maps Web，web，截图 251。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/f288d838-1397-4227-aba7-607c0793a016.webp)

## 用途与归类

保持餐厅列表和地图时查看选中餐厅。地图 → 地点决策 → 列表、详情与地图三栏。

## 布局顺序

侧栏 → 列表 → 详情 → 地图

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 侧栏 | Restaurant results | 截图可见 | 独立于主画布，可纵向阅读 |
| 列表 | Restaurant cards | 截图可见 | 在所属栏内随区块纵向排列 |
| 详情 | Selected restaurant photo / Rating / Actions / Opening hours | 截图可见 | 独立于结果列表，与地图并排 |
| 地图 | Selected and candidate pins | 截图可见 | 主画布在侧栏旁，可容纳多个地图标记 |

## 可复用细节

主画布持续显示，左栏集中承载当前任务的输入和记录。

## 待验证

HTML 使用静态地图占位。实时数据、筛选行为和外部跳转待验证。
