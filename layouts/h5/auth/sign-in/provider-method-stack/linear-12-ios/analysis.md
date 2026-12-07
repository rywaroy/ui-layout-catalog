# 网页认证多方式选择

Linear，iOS App，截图 12。H5 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/00d87b95-a6ac-48a3-9f0b-b42942d2168c.webp)

## 用途与归类

通过第三方、电子邮件、SSO 或通行密钥登入。auth → sign-in → provider-method-stack。

## 布局顺序

浏览栏 → 主体

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 浏览栏 | Cancel、linear.app、后退或分享 | 退出或确认认证来源 | 固定在页边 |
| 主体 | Login to Linear、Continue with Google、Continue with email、SAML SSO、Passkey | 选择登录方式 | 居中按钮栈 |

## 可复用细节

66、80 是从其他路径进入的同一登录选择。

## 待验证

实际身份认证、工作区提交、通知与问题协作结果需实机确认。
