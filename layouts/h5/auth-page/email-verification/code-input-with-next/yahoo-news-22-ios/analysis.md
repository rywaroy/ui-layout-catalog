# 邮箱验证码验证

Yahoo News，iPhone 上访问的移动网页，截图 22。H5 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/5128d721-b2a6-4381-ae23-5193f8fd0181.webp)

## 用途与归类

输入用于验证账户的六位验证码。auth-page → email-verification → code-input-with-next。

## 布局顺序

标题 → 收件邮箱说明 → 验证码 → 下一步

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 头部 | Enter verification code、收件邮箱 | 确认验证码用途和去向 | 在输入前 |
| 验证字段 | 6-digit code、六位输入提示 | 输入邮件验证码 | 单一主要字段 |
| 操作 | Next | 提交验证码 | 紧随输入区 |

## 可复用细节

图 19 为单独的人机验证组件，图 24 为完成验证后的选择页面。

## 待验证

后续交互与截图外内容需另行验证。
