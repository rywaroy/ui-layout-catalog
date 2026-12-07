# 密码重置申请

Wayyy，web，截图 143。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/13e1c061-5d86-48f9-90dc-ca05f3b69d49.webp)

## 用途与归类

用账号邮箱发起密码重置。auth → password → reset-request。

## 布局顺序

页头 → 表单 → 底部

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 页头 | 标识、Password reset | 识别重置流程 | 表单上侧 |
| 表单 | Email address、Continue | 输入邮箱并继续 | 字段与按钮同宽 |
| 底部 | Back to login | 回到登录 | 置于主操作下方 |

## 可复用细节

单输入配单一提交，回登录入口与提交分离。

## 待验证

截图范围外的交互、提交结果和响应式行为待验证。
