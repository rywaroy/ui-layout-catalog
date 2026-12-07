# 第三方日历访问权限勾选

Cron Calendar，iOS App，截图 6。H5 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/7a5f1841-b972-4c48-b65a-c6249163159f.webp)

## 用途与归类

查看请求范围并逐项选择授权。auth → consent → external-scope-checklist。

## 布局顺序

顶栏 → 页头 → 权限项

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 顶栏 | accounts.google.com、取消 | 识别第三方 | 常驻浏览器顶栏 |
| 页头 | Cron wants additional access、当前账号 | 核对授权对象 | 在权限之前 |
| 权限项 | 联系人、日历设置、事件查看和编辑、Learn more、复选框 | 逐条选择 | 每项带简述与复选框 |

## 可复用细节

序号 7 是已勾选，同一页面。

## 待验证

截图外的日历同步、保存和授权结果待验证。
