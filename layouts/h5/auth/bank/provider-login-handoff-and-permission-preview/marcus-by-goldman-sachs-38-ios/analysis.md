# 外部银行登录交接与权限提示

Marcus by Goldman Sachs，iOS App，截图 38。H5 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/da11c044-e60a-445d-b02e-3dddc1d4a2bb.webp)

## 用途与归类

确认所选银行并前往其登录页面。auth → bank → provider-login-handoff-and-permission-preview。

## 布局顺序

顶栏 → 主体 → 底部

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 顶栏 | Plaid、返回、关闭 | 定位外部连接流程 | 独立页头 |
| 主体 | Log in at Wells Fargo、需勾选项目的说明和表单预览 | 了解银行授权步骤 | 图和说明居中 |
| 底部 | Continue to log in | 打开外部登录 | 全宽按钮 |

## 可复用细节

页面提供外部登录前的预览与交接。

## 待验证

实际账户授权、资金提交、文件载入与身份验证需实机确认。
