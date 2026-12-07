# 登录渠道与邮箱密码表单

Grok，web，截图 218。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/9be49f5f-49bc-4e41-8d96-e9f3e8ec9f04.webp)

## 用途与归类

选择第三方继续或用邮箱和密码登录。authentication → login → provider-and-password-stack。

## 布局顺序

认证顶部 → 表单

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 认证顶部 | Grok、Continue with X、Google、Apple | 选择渠道 | 三个渠道并列为纵向同宽按钮 |
| 表单 | Email、Password、Forgot your password?、Login、Sign up | 认证或重置 | 账号与密码上下排列，其他入口围绕主按钮 |

## 可复用细节

219 仅填入凭据并聚焦密码，登录结构相同。

## 待验证

截图之外的提交、流式更新与响应式行为待验证。
