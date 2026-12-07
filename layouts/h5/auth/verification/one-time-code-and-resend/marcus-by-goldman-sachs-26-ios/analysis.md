# 一次性验证码、收件提示与重发

Marcus by Goldman Sachs，iOS App，截图 26。H5 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/963d79ad-37a6-4756-b597-f1d335973574.webp)

## 用途与归类

接收并提交一次性验证码。auth → verification → one-time-code-and-resend。

## 布局顺序

首部 → 验证内容 → 操作

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 首部 | Check your email、Step 3 of 4 或 Enter your one-time code | 说明验证任务 | 流程标题 |
| 验证内容 | 接收地址提示、Enter your code、Resend code 或未收到入口 | 接收并输入 | 单行验证码 |
| 操作 | Verify code 或 Continue | 提交 | 输入后的主按钮 |

## 可复用细节

79 从短信验证进入并唤起数字键盘，仍是单验证码表单。

## 待验证

实际账户授权、资金提交、文件载入与身份验证需实机确认。
