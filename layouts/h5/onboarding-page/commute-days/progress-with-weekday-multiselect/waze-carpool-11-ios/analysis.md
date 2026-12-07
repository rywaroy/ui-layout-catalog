# 选择拼车日期

Waze Carpool，iOS App，截图 11。H5 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/d821e019-07b8-4386-b0fb-25605521383a.webp)

## 用途与归类

选择一周内需要拼车的多天。onboarding-page → commute-days → progress-with-weekday-multiselect。

## 布局顺序

步骤进度 → 日历图示与标题 → 星期选择 → 继续

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 日期组 | Sun 至 Sat、已选工作日样式 | 切换各日是否需要拼车 | 七天横向对齐 |
| 说明 | You can change this at any time | 理解之后可修改 | 跟随星期组 |
| 底部 | Next | 确认范围并继续 | 独立主操作 |

## 可复用细节

一周视图同时表达选中和未选中，后续可在路线设置中调整。

## 待验证

截图外的交互和下一步状态需要另行验证。
