# 渐进式登录凭据与找回密码入口

Duolingo Math，iOS App，截图 82。H5 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/41ed7441-63bc-4e72-8b2d-221f2a0142d6.webp)

## 用途与归类

输入已有账户的邮箱和密码并继续。auth → sign-in → progressive-credentials-and-password-recovery。

## 布局顺序

顶部 → 中央 → 底部

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 顶部 | 返回、进度 | 退出或了解步骤 | 统一向导工具栏 |
| 中央 | Sign in with your account、邮箱、密码、显示图标 | 填写凭据 | 邮箱后出现密码字段 |
| 底部 | Forgot Password、Continue | 恢复账户或登录 | 辅助动作先于主按钮 |

## 可复用细节

80 为只显示已填邮箱的前一步。

## 待验证

教学判定、进度保存与账号操作需在产品中核实。
