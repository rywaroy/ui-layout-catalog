# Authentication challenge

Readymag，web，截图 208。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/f90037b5-2d5a-426d-a5fc-79d9df51bfaa.webp)

## 用途与归类

输入一次性验证码或恢复码继续登录。认证页 → 双重验证 → 单验证码输入与验证。

## 布局顺序

返回 → 居中验证题头 → 验证字段 → 主动作

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 题头 | Authentication challenge、Back | 辨认验证与退回 | 主卡与返回分置 |
| 验证码 | verification or recovery code、Verify | 验证账户 | 单字段与按钮等宽 |

## 可复用细节

200 和 203 是设置时的双重验证浮层，与登录本步骤分别处理。

## 待验证

码长度、失败重试及恢复码消耗待验证。
