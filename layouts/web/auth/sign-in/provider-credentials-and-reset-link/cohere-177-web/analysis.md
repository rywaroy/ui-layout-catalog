# 账户登录与密码找回入口

Cohere，web，截图 177。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/5bcce63c-0fb8-4026-8776-8c6adbfcceb8.webp)

## 用途与归类

通过第三方或邮箱凭据登录。auth → sign-in → provider-credentials-and-reset-link。

## 布局顺序

中央 → 表单 → 尾部

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 中央 | Log In、Google、GitHub | 选择登录方式 | 居中卡上段 |
| 表单 | Email、Password、Forgot Password、Log in | 填凭据或找回 | 字段后接找回入口 |
| 尾部 | 条款与注册 | 切换账户流程 | 主动作后 |

## 可复用细节

182 为填入凭据的同一页面。

## 待验证

模型调用、权限、表单提交和计费结果需实机确认。
