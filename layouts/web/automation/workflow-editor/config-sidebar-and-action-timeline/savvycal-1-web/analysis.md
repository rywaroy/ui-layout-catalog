# 工作流编辑器：规则栏与时间线动作

SavvyCal，web，截图 1。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/50986303-cd0d-4ac3-93f9-0883f0cbcf4a.webp)

## 用途与归类

设置触发条件并编写自动发送的邮件。automation → workflow-editor → config-sidebar-and-action-timeline。

## 布局顺序

左栏 → 右侧时间线 → 动作详情

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 左栏 | 工作流名、触发条件、关联链接、自动附加开关和删除 | 定义适用范围 | 控制区在窄侧栏 |
| 右侧时间线 | Start of event、End of event、动作时间和 Add action | 排序并添加步骤 | 节点沿竖线排列 |
| 动作详情 | Send email、To、From、Subject、Body | 编写自动邮件 | 嵌套卡内并排短字段和富文本 |

## 可复用细节

94 是空白工作流尚未加入动作，101、102 是同一邮件动作在保存或正文编辑状态。

## 待验证

截图之外的同步、发送、保存与实际预约行为待验证。
