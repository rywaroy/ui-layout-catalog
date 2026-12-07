# 登录时的验证码与恢复入口

WeTransfer，web，截图 115。H5 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/53446067-375d-40f6-acc8-81a16d8c1017.webp)

## 用途与归类

输入认证器当前验证码，或进入恢复流程。auth → multifactor → sign-in-code-and-recovery-link。

## 布局顺序

中央 → 下方

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 中央 | 认证器说明、Enter the 6-digit code | 获取并输入验证码 | 紧凑居中列 |
| 下方 | Lost your device、Use the recovery code、Next | 恢复访问或验证登录 | 恢复链接贴在输入与继续按钮之间 |

## 可复用细节

认证门户中的独立验证步骤，未使用原图中的账号信息。

## 待验证

上传下载、权限、时间限制与认证结果需在产品中验证。
