# Enable two-factor authentication

GitHub Web，web，截图 843。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/ca3c98eb-082c-4a2b-85f1-70ee53257d5b.webp)

## 用途与归类

定位验证器设置、扫码区域和确认字段。Settings → Security → AuthenticatorSetup。

## 布局顺序

标题 → 进度 → 列表 → 码块 → 字段 → 动作

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 进度 | Set up / Recovery codes / Done | 查看当前步骤 | 在正文上方横向排列步骤 |
| 列表 | Set up authenticator app | 查阅条目或关联入口 | 相关条目逐行排列 |
| 码块 | Authenticator setup placeholder | 辨认扫码区域 | 方形码区下方附有说明 |
| 字段 | Verification code | 输入或核对资料 | 标签紧贴输入框上方 |
| 动作 | Continue | 进入下一步或执行当前操作 | 优先动作在同组按钮中突出 |

## 可复用细节

在正文上方横向排列步骤。相关条目逐行排列。方形码区下方附有说明。标签紧贴输入框上方。优先动作在同组按钮中突出。

## 待验证

HTML 为静态布局参考。人物照片、代码、表格使用占位示意，账号、付款字段与验证码留空，恢复码和二维码为不可用示意。提交结果、滚动区边界及未显示内容待验证。
