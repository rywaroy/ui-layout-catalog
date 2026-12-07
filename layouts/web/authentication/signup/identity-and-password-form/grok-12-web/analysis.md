# 注册身份字段与确认密码

Grok，web，截图 12。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/54c61c25-d5b1-46a5-a000-8845e0d6d99e.webp)

## 用途与归类

输入个人资料、邮件地址及密码完成注册。authentication → signup → identity-and-password-form。

## 布局顺序

表单主体 → 提交区

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 表单主体 | First name、Last name、Email、Password、Confirm password | 录入账号资料 | 短字段和密码均单列 |
| 提交区 | 人机验证、Sign up | 验证并提交 | 动作置于窄栏底部 |

## 可复用细节

所有字段单列，验证部件位于确认密码与提交之间。

## 待验证

截图之外的提交、流式更新与响应式行为待验证。
