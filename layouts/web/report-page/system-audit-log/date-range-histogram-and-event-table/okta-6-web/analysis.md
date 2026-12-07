# System Log

Okta，web，截图 6。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/9084d3ad-46b6-4ab0-82ec-33e8f215eec9.webp)

## 用途与归类

按时间与关键词查阅审计事件并导出。report-page → system-audit-log → date-range-histogram-and-event-table。

## 布局顺序

日志查询 → 审计结果

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 日志查询 | 时间范围、关键词、过滤重置 | 缩小审计范围 | 单独条件区 |
| 审计结果 | 事件柱图、时间、操作者、事件、目标、CSV | 定位并导出 | 趋势接密集表 |

## 可复用细节

单独条件区；趋势接密集表。

## 待验证

用途依据截图推断，权限、执行、目录数据和保存后的行为待验证。
