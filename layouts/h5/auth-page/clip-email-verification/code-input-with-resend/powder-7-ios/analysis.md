# 游戏片段账户邮箱验证码

Powder，iOS App，截图 7。H5 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/0ccc2895-fb84-4a82-9b8f-349f0093ae4f.webp)

## 用途与归类

填写邮箱收到的验证码并继续。auth-page → clip-email-verification → code-input-with-resend。

## 布局顺序

说明 → 辅助操作 → 表单

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 说明 | Confirm Email、验证码已发往的邮箱 | 确认接收渠道 | 位于输入区之前 |
| 辅助操作 | Send new code | 重新发送 | 紧接说明 |
| 表单 | 数字验证码、Next | 提交验证码 | 纵向排布 |

## 可复用细节

103 和 104 是重发等待及提交状态。

## 待验证

截图外的交互与下一步状态需要另行验证。
