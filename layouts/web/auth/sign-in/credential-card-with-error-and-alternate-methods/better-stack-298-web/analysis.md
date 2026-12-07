# 凭据登录、失败提示与其他认证方式

Better Stack，web，截图 298。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/65b99c72-50cc-4cef-8298-30aef431275c.webp)

## 用途与归类

输入邮箱密码并处理登录失败。auth → sign-in → credential-card-with-error-and-alternate-methods。

## 布局顺序

主体 → 凭据 → 下方

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 主体 | Welcome back、Invalid email or password | 定位登录及纠正错误 | 反馈在凭据之前 |
| 凭据 | Email、Password、Sign in | 提交认证 | 窄列输入 |
| 下方 | magic link、Single Sign-On | 选其他方式 | 次级入口 |

## 可复用细节

296、297 是填写前或填写中的同一登录界面。

## 待验证

真实告警、运行数据、保存、集成和付款结果需实机确认。
