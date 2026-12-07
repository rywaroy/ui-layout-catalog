# 邮箱与第三方统一认证卡

Elicit，web，截图 8。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/a71905b0-a5e7-4f69-a750-a3db44cf3fd3.webp)

## 用途与归类

注册账户，或选择已有账号登录。auth → credentials → provider-and-form。

## 布局顺序

顶部 → 第三方 → 表单

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 顶部 | Elicit 标识、Sign Up、Sign in | 辨识认证入口 | 居中卡片 |
| 第三方 | Continue with GitHub、Continue with Google | 选择身份服务 | 先于邮箱字段 |
| 表单 | Email、Password、Sign Up | 填写邮箱和密码 | 纵向堆叠 |

## 可复用细节

登录版本额外提供忘记密码，凭据表单与第三方入口沿用同一结构。

## 待验证

截图外的生成、保存、导出和权限状态待验证。
