# 代理对话记录

PlayAI，web，截图 4。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/849a0ebb-86bd-4d8b-897f-8d3f650085b5.webp)

## 用途与归类

查看代理通话元数据和单条记录入口。list-page → agent-conversations → table-with-per-row-transcript-and-feedback。

## 布局顺序

工作区侧栏 → 对话表头 → 通话行与操作

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 字段 | Agent In Use、Date、Duration、Caller ID、Convo ID | 核对参与代理与标识 | 横向列对齐 |
| 逐行操作 | Transcript、正负反馈 | 打开文字记录或标注表现 | 与对应通话同排 |
| 导航 | 代理、对话和模板侧栏 | 从管理模块进入记录页 | 复用工作区外框 |

## 可复用细节

91 是表格加载，92 是文字记录抽屉，93 为反馈后的行状态。

## 待验证

截图外的后续操作需另行验证。
