# 附件对话与底部追问

Claude，web，截图 1。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/6531e2e8-76ed-449b-9ecc-1b121851488a.webp)

## 用途与归类

围绕已提交的附件阅读回复并追问。conversation-page → assistant-thread → attachment-answer-and-bottom-composer。

## 布局顺序

顶部 → 中央 → 底部

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 顶部 | 品牌、聊天名称和工具项 | 确认对话 | 细工具栏跨全宽 |
| 中央 | 附件、用户提问、长回复及项目编号 | 阅读上下文 | 居中窄列按消息先后排列 |
| 底部 | Reply to Claude、模型、工具图标 | 输入追问 | 编辑器保持消息列宽 |

## 可复用细节

附件预览独占提问上方区域。

## 待验证

截图以外的控件行为和响应式布局待验证。
