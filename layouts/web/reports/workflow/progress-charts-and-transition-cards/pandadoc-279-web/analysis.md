# Workflow overview

PandaDoc Web，web，截图 279。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/7c205d8d-0c99-43ae-9826-38dc68200860.webp)

## 用途与归类

查看文档阶段进度和转换时间。reports。

## 布局顺序

报告导航 → 标题 → 操作 → 开关 → 图表 → 网格

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 操作 | Date range / Filter by workspace | 操作入口，点击结果待验证 | 同层级入口在一条操作行集中 |
| 开关 | Include deleted documents | 操作入口，点击结果待验证 | 状态控件和对应设置说明对齐在同行 |
| 图表 | Document progress | 截图可见区块 | 时间序列图靠近汇总指标并与下方细分对齐 |
| 网格 | Total document progress / Status transition time / Total transition time | 截图可见区块 | 候选对象各占一格，方便横向比较 |

## 可复用细节

同层级入口在一条操作行集中。状态控件和对应设置说明对齐在同行。时间序列图靠近汇总指标并与下方细分对齐。候选对象各占一格，方便横向比较。

## 待验证

HTML 使用通用样式及示例内容。联系人、合同、签名、币额和文档均采用占位，编辑、签署、审批与自动化等操作待验证。
