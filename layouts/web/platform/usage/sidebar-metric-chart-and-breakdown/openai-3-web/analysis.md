# Usage

OpenAI Web，web，截图 3。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/c8f8aaa1-fb39-4567-9068-cf4428187cfb.webp)

## 用途与归类

按日期核对花费走势和各类 API 用量。platform。

## 布局顺序

平台侧栏 → 标题 → 操作 → 网格 → 图表 → 网格

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 操作 | Date range / Group by / Export | 操作入口，点击结果待验证 | 同层级入口在一条操作行集中 |
| 网格 | Total spend / Requests / Budget | 截图可见区块 | 候选对象各占一格，方便横向比较 |
| 图表 | Spend over time | 截图可见区块 | 时间序列图靠近汇总指标并与下方细分对齐 |
| 网格 | API capabilities / Completions / Images | 截图可见区块 | 候选对象各占一格，方便横向比较 |

## 可复用细节

同层级入口在一条操作行集中。候选对象各占一格，方便横向比较。时间序列图靠近汇总指标并与下方细分对齐。

## 待验证

HTML 采用通用界面样式与示例内容。账单、账户、模型结果、生成媒体和验证码均用占位，实际操作待验证。
