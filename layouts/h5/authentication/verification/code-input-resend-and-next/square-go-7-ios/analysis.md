# 验证码输入、重发和继续

Square Go，iOS App，截图 7。H5 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/db2c24ba-34e4-4903-a28d-04ae6e24305b.webp)

## 用途与归类

输入发送到手机的验证码。authentication → verification → code-input-resend-and-next。

## 布局顺序

题头及字段 → 控制

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 题头及字段 | Enter the code sent to、号码、Verification code | 确认身份 | 号码随题头显示，单字段 |
| 控制 | Resend、Next | 重发或推进 | 重发在表单后，主键较低 |

## 可复用细节

单一输入下增加独立重发链接，手机号示例化。

## 待验证

截图之外的实时可用性、预订、通知和提交行为待验证。
