# Authorize application

GitHub Web，web，截图 563。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/a75f0c65-3493-4abf-8303-4d4da22928ef.webp)

## 用途与归类

查看第三方应用申请的权限后决定是否授权。Auth → Integration → PermissionReview。

## 布局顺序

标题 → 列表 → 提示框 → 动作

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 列表 | Verify your identity / Know which resources you can access / Act on your behalf | 查阅条目或关联入口 | 相关条目逐行排列 |
| 提示框 | Review the permissions requested | 查看提醒和错误 | 提示紧贴相关控件 |
| 动作 | Cancel / Authorize | 进入下一步或执行当前操作 | 优先动作在同组按钮中突出 |

## 可复用细节

相关条目逐行排列。提示紧贴相关控件。优先动作在同组按钮中突出。

## 待验证

HTML 为静态布局参考。人物照片、代码、表格使用占位示意，账号、付款字段与验证码留空，恢复码和二维码为不可用示意。提交结果、滚动区边界及未显示内容待验证。
