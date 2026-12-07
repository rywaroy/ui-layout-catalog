# 值班轮换时间轴

GitLab，web，截图 308。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/4dc8d4a5-d667-4d6e-a1f8-046d823cc9f7.webp)

## 用途与归类

查看指定日期范围内的值班分配。schedule → on-call → timeline。

## 布局顺序

页首 → 日程卡 → 日期网格

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 页首 | On-call schedules、Add schedule | 管理排班 | 位于日程卡上方 |
| 日程卡 | Project A、Asia/Singapore、Rotations、Add a rotation、2 weeks | 查看时区、增添轮换及调整日期范围 | 位于日历网格顶部 |
| 日期网格 | 日期列、Rotation #1、彩色值班段 | 比较人员覆盖时间 | 横向时间轴 |

## 可复用细节

以上区块可作为布局骨架，操作入口按各区块所列顺序布置。

## 待验证

仅依据截图记录可见状态，后续交互与响应式行为待验证。
