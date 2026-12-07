# A/B 实验的对照流程与控制

Churnkey，web，截图 94。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/c9a7d630-6644-4b31-be6a-ca70251b8019.webp)

## 用途与归类

检查两组取消流程并管理实验进度。experiments → ab-test → paired-flow-summary-and-lifecycle-actions。

## 布局顺序

实验控件 → 变体

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 实验控件 | 实验名、已分流会话数、View Results、Finish、Pause | 管理实验 | 生命周期入口集中在分组头 |
| 变体 | 两组流程、受众、优惠、编辑 | 核对对照条件 | 一条标识线连接嵌套的流程区 |

## 可复用细节

93 展示实验尚未开始的状态。

## 待验证

截图可确认结构，权限、发送、发布和数据统计行为待验证。
