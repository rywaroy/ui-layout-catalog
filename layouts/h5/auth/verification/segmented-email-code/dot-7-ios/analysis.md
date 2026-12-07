# 分格邮箱验证码确认

Dot，iOS App，截图 7。H5 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/3c2bb6cc-24e4-4358-8b19-02c3fa4806f5.webp)

## 用途与归类

输入六位代码并查看重发倒计时。auth → verification → segmented-email-code。

## 布局顺序

页首 → 验证码 → 操作

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 页首 | Confirm your email、目标邮箱 | 确认验证地址 | 在输入前 |
| 验证码 | 六个独立数字格 | 录入验证码 | 等距横排 |
| 操作 | Resend in 12s、Continue | 查看重发计时并提交 | 重发位于字段下方 |

## 可复用细节

分格反馈录入位置，重发文案独立展示。

## 待验证

截图外的权限、发送和提交行为待验证。
