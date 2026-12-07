# 看板数据仪表盘

Trello，web，截图 220。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/9694e088-ab90-4ec5-8516-8870180c37ee.webp)

## 用途与归类

查看任务按成员与标签的分布。analytics-page → board-dashboard → chart-tile-grid-with-add-chart。

## 布局顺序

功能栏 → 图表区 → 新增

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 功能栏 | Dashboard 选中、看板名称及工具 | 切换视图 | 保持看板上下文 |
| 图表区 | Cards per member、Cards per label、坐标及菜单 | 比较卡片分布 | 等宽卡并列 |
| 新增 | 加号空卡 | 添加指标 | 位于现有图表之后 |

## 可复用细节

HTML 使用示例柱图。

## 待验证

截图外的交互和结果需另行验证。
