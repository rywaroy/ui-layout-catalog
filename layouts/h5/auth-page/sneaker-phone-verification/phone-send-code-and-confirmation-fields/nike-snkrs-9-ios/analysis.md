# 手机号与验证码验证

Nike SNKRS，iOS App，截图 9。H5 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/77d3eb80-58b9-48df-8a9c-bcf4d98c0e62.webp)

## 用途与归类

在同一页发送验证码并填写以继续。auth-page → sneaker-phone-verification → phone-send-code-and-confirmation-fields。

## 布局顺序

标题 → 发送行 → 验证

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 标题 | Verify Your Mobile Number、说明、关闭 | 识别安全验证任务 | 位于输入前 |
| 发送行 | 区号、Mobile Number、Send Code | 发送一次性验证码 | 号码与发送操作同行 |
| 验证 | Enter Code、Continue | 录入验证码并提交 | 独立第二行 |

## 可复用细节

发送动作与提交动作分开。

## 待验证

截图外的交互和下一步状态需要另行验证。
