# 邮箱验证码与重发入口

Jasper，web，截图 14。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/99f83ccc-f855-49d8-9df1-0b303ba726ab.webp)

## 用途与归类

填写邮箱收到的安全代码。authentication → email-verification → code-field-and-resend。

## 布局顺序

上部 → 主体 → 下部

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 上部 | Check your email、提示说明、邮箱 | 确认收件地址 | 窄栏标题和文案左对齐 |
| 主体 | Code、Continue | 验证代码 | 字段和按钮通栏 |
| 下部 | Didn’t get the code?、Resend | 重发代码 | 独立辅助行 |

## 可复用细节

13 显示未通过输入校验的状态。

## 待验证

截图之外的交互、滚动状态和响应式变化待验证。
