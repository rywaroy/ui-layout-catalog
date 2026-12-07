# Verification code

Slack iOS，iOS App，截图 315。H5 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/66dcd71e-227a-4a86-97ca-9fb170d03a27.webp)

## 用途与归类

输入邮件验证码并在出错时重新发送。Auth → Verify → Code。

## 布局顺序

标题 → 正文 → 验证码 → 正文 → 按钮

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 正文 | Enter the code that we sent you. | 阅读说明 | 按阅读顺序显示在对应操作之前或之后 |
| 验证码 | Verification code | 输入邮件验证码 | 等宽数字输入横向并排 |
| 正文 | Incorrect verification code. Please try again. | 阅读说明 | 按阅读顺序显示在对应操作之前或之后 |
| 按钮 | Resend code / Open email client | 执行主要与次要操作 | 在同一操作区域分组排列 |

## 可复用细节

按阅读顺序显示在对应操作之前或之后。等宽数字输入横向并排。在同一操作区域分组排列。

## 待验证

HTML 使用静态示意头像、消息、媒体、波形及通话画面。个人邮箱和验证码使用示例或空字段，提交、推送和通话交互待验证。
