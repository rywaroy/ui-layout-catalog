# 付款恢复分析与邮件追踪

Churnkey，web，截图 117。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/c10d4658-1fc9-4a25-8e5c-f14e59916377.webp)

## 用途与归类

对照累计回收、催收节奏及邮件送达效果。analytics → recovery → cumulative-metrics-timeline-and-tracking。

## 布局顺序

表现区 → 追踪区 → 诊断区

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 表现区 | Lifetime Performance、Total Recovered、Subscriptions Recovered、Campaigns in Progress | 衡量回收成果 | 主列数值旁为活动节奏 |
| 追踪区 | Email Performance、Email Tracking、Send Delay、Sent、Opened、Clicked、预览编辑 | 查询邮件效果 | 独立筛选和表格 |
| 诊断区 | Recovery Breakdowns、拒付原因和恢复率 | 判断付款失败构成 | 下方按维度分表 |

## 可复用细节

120 下滚至邮件跟踪表和恢复细分；126 属于上线前的预览态。

## 待验证

截图可确认结构，权限、发送、发布和数据统计行为待验证。
