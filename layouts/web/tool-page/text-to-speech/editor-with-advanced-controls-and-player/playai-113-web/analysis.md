# 文本转语音工作台

PlayAI，web，截图 113。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/8071a942-5e36-42d0-b1ec-0f7d160ffc11.webp)

## 用途与归类

编辑文本并控制语音生成参数。tool-page → text-to-speech → editor-with-advanced-controls-and-player。

## 布局顺序

语言、声音和模型 → 文本编辑及生成 → 右栏统计和参数 → 播放

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 编辑区 | Language、Voice、Model、文本框、Generate Speech | 设置并生成语音 | 承担主任务 |
| 右栏 | Generated Audio Stats、采样率与多个滑杆 | 查看耗时、调节速度等参数 | 与文本区并排 |
| 播放区 | 播放、进度、音频操作 | 试听生成结果 | 靠近页面底部 |

## 可复用细节

参数和生成文本并列可见。HTML 仅演示工作台外观及原生输入控件。

## 待验证

截图外的后续操作需另行验证。
