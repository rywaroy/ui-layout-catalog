# 已发送记录列表与到期提示

WeTransfer，iOS App，截图 22。H5 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/029314a7-be84-48b2-87d2-2e6c6093636b.webp)

## 用途与归类

查看发送对象、文件大小和到期状态。transfer → history → sent-transfer-list-with-expiration-status。

## 布局顺序

顶部 → 列表 → 底部

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 顶部 | Sent | 确认已发送列表 | 标题在白色内容区顶端 |
| 列表 | 传输标题、收件人或链接、文件信息、Expires | 打开发送记录 | 文件缩略图区与多行摘要并排 |
| 底部 | 添加、Sent、Received、Account | 访问其他区 | 固定任务切换 |

## 可复用细节

60 在同一列表更新到期状态。

## 待验证

上传下载、权限、时间限制与认证结果需在产品中验证。
