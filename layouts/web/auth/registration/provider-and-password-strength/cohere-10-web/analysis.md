# 注册入口与密码强度反馈

Cohere，web，截图 10。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/66b15ddc-fe66-4943-b50c-f8ac29bf9ffb.webp)

## 用途与归类

使用外部身份或邮箱创建账号。auth → registration → provider-and-password-strength。

## 布局顺序

中央 → 凭据 → 下方

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 中央 | Create your account、Google、GitHub | 选择认证方式 | 居中卡上部 |
| 凭据 | Email、Password、强度提示、Sign up | 设置凭据并提交 | 字段纵排并显示强度 |
| 下方 | 服务条款、隐私政策、登录 | 核对协议或切换流程 | 主按钮后 |

## 可复用细节

8 与 9 展示相同表单的空值和输入中状态。

## 待验证

模型调用、权限、表单提交和计费结果需实机确认。
