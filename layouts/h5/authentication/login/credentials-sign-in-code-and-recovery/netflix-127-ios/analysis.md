# 登录凭据、验证码登录与密码找回

Netflix，iOS App，截图 127。H5 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/7a3e234f-9331-4e0d-8ef2-de4346a4c3dd.webp)

## 用途与归类

通过密码或登录代码进入账户。authentication → login → credentials-sign-in-code-and-recovery。

## 布局顺序

顶部 → 主体 → 下部

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 顶部 | 标志、返回、Help | 确认登录服务 | 图标沿导航两端 |
| 主体 | Email or phone number、Password、Sign In、Use a Sign-In Code | 选择认证方式 | 常规凭据在前，代码方式次级 |
| 下部 | Forgot Password、校验说明 | 诊断账户问题 | 小字辅助链接后接说明 |

## 可复用细节

预览保留功能入口但无真实凭据。

## 待验证

截图之外的交互、媒体播放及滚动方式待验证。
