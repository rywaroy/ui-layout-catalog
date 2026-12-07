# 注册凭据与验证码校验表单

Wikipedia，iOS App，截图 8。H5 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/0502ff4f-35a6-419a-b998-d9ab7ee10ee7.webp)

## 用途与归类

填入账户资料及图形安全验证。auth → registration → credentials-and-captcha-challenge。

## 布局顺序

顶部 → 凭据 → 安全

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 顶部 | Create a new account、关闭、Log in | 定位注册并返回登录 | 字段前 |
| 凭据 | Username、Password、Confirm password、可选 Email | 设置登录信息 | 纵向字段 |
| 安全 | CAPTCHA security check、图片、刷新、帮助、输入和 Create your account | 完成挑战并注册 | 挑战图和字段相邻 |

## 可复用细节

9 是填写完成的同一表单。

## 待验证

实际内容更新、编辑发布、阅读同步和账户状态需实机确认。
