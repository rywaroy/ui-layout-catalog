# 拼车行程计划

Waze Carpool，iOS App，截图 16。H5 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/965774a6-de8e-4bae-827f-3a166365070a.webp)

## 用途与归类

按日期查看往返通勤并管理乘车需求。list-page → carpool-trip-planner → day-grouped-rides-with-need-toggle。

## 布局顺序

工具栏 → 日期卡及需求开关 → 两向行程和匹配提示

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 头部 | Carpool、邀请、消息、设置 | 进入辅助任务 | 在日期列表前 |
| 日期组 | Today、Tomorrow、星期、I need a ride | 切换是否需要安排 | 每个日期单独控制 |
| 行程 | Ride home、Ride to work、时间、司机头像或状态 | 查看匹配或打开行程 | 一天能包含多个方向 |

## 可复用细节

37 为行程请求状态变化后的同一日期列表。

## 待验证

截图外的交互和下一步状态需要另行验证。
