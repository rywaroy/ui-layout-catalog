# 邮箱验证失败与重发入口

Grok，web，截图 21。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/01507877-98cd-4172-b63c-611b4191c27b.webp)

## 用途与归类

了解验证失败并重发邮件。authentication → verification-error → status-card-and-resend。

## 布局顺序

核心反馈 → 屏幕角落

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 核心反馈 | Verification Failed、失败原因说明、Resend email | 查看状态并重试 | 简短内容集中在小卡 |
| 屏幕角落 | Email sent 提示 | 查看重发结果 | 临时反馈远离主卡 |

## 可复用细节

反馈卡在空白页面中独立居中，右下条是动作反馈。

## 待验证

截图之外的提交、流式更新与响应式行为待验证。
