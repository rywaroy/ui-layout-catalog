# 气泡效果的全屏发送预览

Messages，iOS App，截图 18。H5 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/dc6cd9aa-4988-4f2f-912d-33540ad0f881.webp)

## 用途与归类

比较气泡动画后发送消息。editor → message-effect → bubble-preview-and-vertical-effect-selector。

## 布局顺序

上方 → 主体 → 下方

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 上方 | Send with effect、Bubble／Screen 切换 | 选择效果类别 | 分段切换居中 |
| 主体 | 消息气泡、Slam 等效果及纵向选择控件 | 预览动画并选择 | 消息对齐右侧效果列表 |
| 下方 | 关闭操作 | 取消预览 | 位于效果组旁 |

## 可复用细节

22、23 选择全屏效果后改为主画面动画与底部分页点。

## 待验证

截图之外的操作行为及系统控件状态待验证。
