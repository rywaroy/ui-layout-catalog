# Design 模式

v0，web，截图 29。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/50fc0b2c-d34f-40d5-b88f-25bc8bc2af40.webp)

## 用途与归类

在生成页面上选取元素并保存或重置修改。编辑页 → 页面微调 → 选中画布与修改控制。

## 布局顺序

项目工具及模式 → 左侧设计说明、右选择画布 → 画布底部保存

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 左侧 | Chat、Design 选中、Select an element on the preview to make changes、输入框 | 选择元素 | 主区域为空并说明待选 |
| 画布 | 蓝色边框、Unsaved Changes、Reset、Save | 画布选择与变更动作 | 状态和按钮贴画布底部 |

## 可复用细节

设计模式有独立待选元素提示与画布变更控制。

## 待验证

选中后弹出的编辑控件与保存影响待验证。
