# Login

Houseparty，iOS App，截图 1。H5 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/a492bed0-2d63-44c3-adfb-c9ecf57ea619.webp)

## 用途与归类

通过邮箱或用户名和密码登录。认证页 → 登录 → 两字段与底部继续。

## 布局顺序

返回与标题 → 两个字段 → 找回密码 → 下一步 → 键盘

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 字段区 | Email or Username、Password、Forgot Password? | 录入和找回 | 两个输入框同宽，恢复入口居中 |
| 操作区 | Next、键盘 | 提交并输入 | 按钮紧贴键盘上方 |

## 可复用细节

HTML 由浏览器处理软键盘。

## 待验证

密码错误与提交条件待验证。
