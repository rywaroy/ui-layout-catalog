# 单个事件状态、处置动作与时间线

Better Stack，web，截图 49。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/e44b48d3-4d46-4e48-9633-ef277c3e59ad.webp)

## 用途与归类

确认事件并查看原因和处置记录。detail → incident → status-actions-context-and-timeline。

## 布局顺序

上部 → 信息 → 下部

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 上部 | Manually reported、事件标题、Escalate、Resolve、Acknowledged | 判断处置状态 |  标题与动作并排 |
| 信息 | Cause、Created by、Started at、Length、Escalation | 核对背景 | 分组卡与短指标 |
| 下部 | Metadata、Timeline | 跟踪进展 | 按时间列出记录 |

## 可复用细节

52 向下滚到元数据和时间线，46 为临时升级弹窗。

## 待验证

真实告警、运行数据、保存、集成和付款结果需实机确认。
