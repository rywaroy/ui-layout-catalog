# Design Process Workflow

Jira，web，截图 448。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/0aa44dec-c9c7-4c34-bafd-5b7e2dfba15d.webp)

## 用途与归类

审核全局工作流的状态和迁移。设置 / 工作流 / 管理外壳与垂直图。

## 布局顺序

全局导航 → 侧栏与工作区并排 → 标题 → 切换 → 流程 → 操作；右侧为辅助区

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 切换 | Diagram / Text | 截图可见 | 随主内容依次排列 |
| 流程 | Open / Backlog / In progress / Awaiting review / Approved | 截图可见 | 节点由连线表示顺序和分支 |
| 侧栏 | Selected status / Transition options | 截图可见 | 独立于主内容列，在右侧显示辅助属性 |
| 操作 | Add status / Add transition | 截图可见 | 随主内容依次排列 |

## 可复用细节

节点由连线表示顺序和分支。独立于主内容列，在右侧显示辅助属性。

## 待验证

真实筛选、拖放和保存后的行为待验证。HTML 采用示意工作项、图表和图像。
