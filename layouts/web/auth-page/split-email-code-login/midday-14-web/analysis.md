# Welcome to Midday · Verify Email

Midday，web，截图 14。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/578d5d95-91c8-4f18-bb0e-4a74e8aa8418.webp)

## 用途与归类

输入发送到邮箱的短码并核对登录方式。auth-page → split-email-code-login。

## 布局顺序

验证 → 替代登录

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 验证 | 验证码、重发 | 输入或重新获取 | 右窄栏 |
| 替代登录 | Google、Apple、GitHub | 切换方式 | 验证码区之前 |

## 可复用细节

六位短码和重发关系紧密，同时保留上方身份提供方。

## 待验证

截图支持可见结构。数据同步、保存、交付与权限行为待验证。
