# 上传进度环与文件数量

WeTransfer，iOS App，截图 37。H5 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/0cdabf69-0ff3-45ba-9856-112785793c78.webp)

## 用途与归类

观察正在传输的批次进度。transfer → status → circular-upload-progress-and-file-count。

## 布局顺序

顶部 → 中央

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 顶部 | Cancel 或 Close | 取消或关闭 | 独立轻量入口 |
| 中央 | 百分比、Transferring、Sending files | 判断完成度 | 百分比环在状态说明之上 |

## 可复用细节

45 为完成上传后的收尾状态，仍沿用进度环。

## 待验证

上传下载、权限、时间限制与认证结果需在产品中验证。
