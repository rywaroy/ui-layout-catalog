# 邮件登录验证码与目标地址提示

Linear，iOS App，截图 15。H5 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/5e08af75-3919-4ccd-9e33-07dad7206056.webp)

## 用途与归类

输入临时验证码完成登录。auth → verification → login-code-with-sent-address。

## 布局顺序

顶部 → 主体 → 尾部

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 顶部 | 内置浏览器导航 | 退出当前认证 | 固定边缘 |
| 主体 | Check your email、已发送说明与地址、Enter code、Continue with login code | 核对收件地址并提交 | 说明位于代码输入前 |
| 尾部 | Back to login | 返回流程 | 次要链接 |

## 可复用细节

83 同一表单，84 显示填入编码和系统键盘。

## 待验证

实际身份认证、工作区提交、通知与问题协作结果需实机确认。
