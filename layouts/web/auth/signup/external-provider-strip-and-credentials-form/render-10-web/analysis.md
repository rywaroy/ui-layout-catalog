# 账号注册的服务商按钮与邮箱表单

Render，web，截图 10。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/31e20094-dad6-4d15-8868-5bbeb8fde45a.webp)

## 用途与归类

用代码提供商账号或邮箱创建账户。auth → signup → external-provider-strip-and-credentials-form。

## 布局顺序

上方 → 主体 → 尾部

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 上方 | Create an account、外部认证提供商 | 选择创建方式 | 窄栏顶部带横向按钮 |
| 主体 | Email、Password、同意条款、Create Account | 填写凭据并提交 | 短字段单列，主要动作在说明之后 |
| 尾部 | 已有账户入口 | 切换登录 | 轻量链接在卡末 |

## 可复用细节

第三方认证为界面示意。

## 待验证

配置提交、构建状态、权限和计费需在产品中核实。
