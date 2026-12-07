# 登录安全与更改密码

Cohere，web，截图 174。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/95959ff5-23b9-4906-aec1-b972a59bfc90.webp)

## 用途与归类

输入旧密码和新密码并检查强度。settings → security → password-form-with-strength-feedback。

## 布局顺序

上部 → 表单 → 动作

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 上部 | Profile、Login & Security | 定位安全标签 | 设置页头 |
| 表单 | Current password、New password、Confirm password、强度条 | 更新凭据 | 字段连续纵排，强度靠近新密码组 |
| 动作 | Cancel、Save | 保存或返回 | 字段后 |

## 可复用细节

178 的账户删除确认浮层属于另一个标签下的临时状态。

## 待验证

模型调用、权限、表单提交和计费结果需实机确认。
