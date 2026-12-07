# Animations and Performance

Telegram Web，桌面画面（队列来源标为 android），截图 287。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/86fec896-dc8f-487c-9a21-961523be0cf1.webp)

## 用途与归类

配置动画与性能选项。设置 → 性能 → 阈值与动画开关。

## 布局顺序

标题 → 左·滑杆 → 左·多选 → 右·会话背景

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 左·滑杆 | Animation Level | 调整强度或音量 | 标签和滑轨位于同一行 |
| 左·多选 | Interface Animations / Page Transitions / Message Sending Animation / Media Viewer Animations | 逐项确认或切换设置 | 复选框与文字逐行对齐 |
| 右·会话背景 | Conversation workspace | 识别闲置或预览工作区 | 工作区占据会话列表之外的宽幅 |

## 可复用细节

标签和滑轨位于同一行。复选框与文字逐行对齐。工作区占据会话列表之外的宽幅。

## 待验证

会话、头像、媒体与扫码图使用静态示意。密码和链接留空。消息发送、通话和权限变更待验证。
