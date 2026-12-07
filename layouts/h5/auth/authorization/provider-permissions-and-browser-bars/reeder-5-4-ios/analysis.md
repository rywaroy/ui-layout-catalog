# 第三方账户授权与权限说明

Reeder 5，iOS App，截图 4。H5 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/81e5e196-545b-4d6f-bec0-ba856eca4da8.webp)

## 用途与归类

核对阅读应用请求的账户权限。auth → authorization → provider-permissions-and-browser-bars。

## 布局顺序

浏览器栏 → 授权主体 → 底部

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 浏览器栏 | Done、getpocket.com、刷新 | 检查外部来源或返回 | 顶部 |
| 授权主体 | Pocket、Reeder、This application will be able to、添加移除修改条目 | 了解应用申请的操作范围 | 应用身份在权限列表前 |
| 底部 | Cookie 选择、浏览器操作 | 处理网站设置 | 在授权内容下 |

## 可复用细节

浏览器内的授权主体清晰，Cookie 提示仅在下部。

## 待验证

实际同步、外部授权和设置保存的结果需实机确认。
