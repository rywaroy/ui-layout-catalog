# 认证入口的多渠道注册

Grok，web，截图 11。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/42b54ce8-0e44-4b97-9056-31c70cf93e49.webp)

## 用途与归类

选择第三方账号或以邮箱开始注册。authentication → signup → provider-options-and-email-submit。

## 布局顺序

认证列上部 → 认证列下部

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 认证列上部 | Grok、Sign up with X、Google、Apple | 选择第三方注册 | 三个按钮同宽纵排 |
| 认证列下部 | 人机验证、Email、Submit、Sign in | 以邮件开始或切换登录 | 字段与渠道按钮左对齐 |

## 可复用细节

入口只收集邮箱，12 后续新增个人资料和密码。

## 待验证

截图之外的提交、流式更新与响应式行为待验证。
