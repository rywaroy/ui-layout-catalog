# 邮箱登录步骤

Powder，iOS App，截图 2。H5 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/d53ef9ab-5d82-42d7-8ca7-aacfdd41bca1.webp)

## 用途与归类

输入邮箱以继续身份验证。auth-page → clip-account-identifier → single-input-with-next。

## 布局顺序

顶部 → 输入 → 操作

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 顶部 | email、返回 | 定位登录步骤 | 独立于表单 |
| 输入 | 邮箱占位示例 | 输入邮箱 | 单一全宽字段 |
| 操作 | Next | 继续验证 | 字段下方，截图为空值状态 |

## 可复用细节

9 同样为单字段和继续操作，内容变为设置用户名。输入法由设备显示。

## 待验证

截图外的交互与下一步状态需要另行验证。
