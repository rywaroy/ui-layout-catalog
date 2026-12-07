# Password Reset

Assembly，web，截图 151。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/b4472577-75d5-480a-b80a-ea98a20c4bd0.webp)

## 用途与归类

为指定邮箱请求密码重置链接。认证页 → 邮箱找回 → 窄表单和重置动作。

## 布局顺序

居中标题 → 邮箱输入卡 → 重置按钮及发送反馈

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 卡片 | Password Reset、Email address、Reset password | 发送邮件 | 标题独立置于小表单上 |
| 反馈 | Reset Password Email Sent | 临时发送提示 | 画面角落，与表单分离 |

## 可复用细节

真实邮箱省略，预览展示默认提交前状态。

## 待验证

邮件重试、角落提示消失和无效地址待验证。
