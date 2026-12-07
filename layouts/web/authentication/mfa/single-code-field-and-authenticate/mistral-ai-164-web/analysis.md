# 双重验证的单代码表单

Mistral AI，web，截图 164。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/132a7937-c982-45aa-81c9-87b3aec84322.webp)

## 用途与归类

录入账号验证器的一次性代码。authentication → mfa → single-code-field-and-authenticate。

## 布局顺序

主体上方 → 主体 → 下部

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 主体上方 | Two Factor Authentication、说明 | 确认第二步验证 | 小卡居中 |
| 主体 | Authentication code、Authenticate | 核对并提交 | 一个输入框后接通栏按钮 |
| 下部 | Logout 或其他提示 | 结束本次验证 | 弱化次入口 |

## 可复用细节

验证码输入为单一整行字段。

## 待验证

截图之外的提交、测试及响应式行为待验证。
