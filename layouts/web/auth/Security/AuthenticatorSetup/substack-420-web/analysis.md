# Turn on two-factor authentication

Substack Web，web，截图 420。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/7ac9cfb0-ce34-4f78-9154-5b4f7a65db32.webp)

## 用途与归类

查看应用验证的步骤和验证码输入位置。Auth → Security → AuthenticatorSetup。

## 布局顺序

标题 → 进度 → 代码 → 字段 → 动作

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 进度 | Set up an authenticator app / Link your app / Enter confirmation code | 确认当前任务的步骤 | 步骤按处理顺序横向排列 |
| 代码 | Authenticator QR placeholder | 查看代码区或安全码的占位 | 等宽文本位于独立画幅 |
| 字段 | Confirmation code | 填写、查找或发送内容 | 字段标签紧贴输入框 |
| 动作 | Continue | 操作当前页面或进入下一步 | 按钮聚集在下方或内容末端 |

## 可复用细节

步骤按处理顺序横向排列。等宽文本位于独立画幅。字段标签紧贴输入框。按钮聚集在下方或内容末端。

## 待验证

HTML 使用静态封面、播放器、图表和示例内容。账号、收件信息和验证码留空，二维码使用不可扫描的文字占位。实际发布、付款及音频播放待验证。
