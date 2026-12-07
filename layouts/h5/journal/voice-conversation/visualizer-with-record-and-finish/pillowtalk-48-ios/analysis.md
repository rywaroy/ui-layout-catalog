# 语音对话的波形和录音操作

Pillowtalk，iOS App，截图 48。H5 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/8518a2f0-022b-46ea-a3b1-eda3a1405048.webp)

## 用途与归类

录制、发送或结束一段语音对话。journal → voice-conversation → visualizer-with-record-and-finish。

## 布局顺序

状态 → 操作

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 状态 | Yap、关闭、更多、波形 | 识别当前语音步骤 | 全屏可视化占中部 |
| 操作 | Interrupt、Send 或生成回复、Night mode、Finish yap | 暂停或推进会话 | 录音按钮居中，附加开关靠右 |

## 可复用细节

5 是生成回复，47 是录完等待发送，均使用相同视觉和按钮区。

## 待验证

截图可确认可见结构，记录处理、权限和实际交互结果待验证。
