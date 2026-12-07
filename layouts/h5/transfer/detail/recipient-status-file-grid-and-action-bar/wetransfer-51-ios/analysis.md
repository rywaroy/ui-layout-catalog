# 传输详情、文件网格与底栏动作

WeTransfer，iOS App，截图 51。H5 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/7b061f61-ec50-47bd-b74c-671eeee36668.webp)

## 用途与归类

确认收件人与下载状态，下载或分享这批文件。transfer → detail → recipient-status-file-grid-and-action-bar。

## 布局顺序

上方 → 中部 → 底部

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 上方 | Sent to、收件邮箱、Downloaded、标题和附言 | 核对收件与进度 | 元信息居中 |
| 中部 | 件数、体积、发送时间、到期时间、文件缩略卡 | 检查内容与有效期 | 摘要后接双列网格 |
| 底部 | Share link、Download all、Delete | 处理整批文件 | 底栏按钮并列 |

## 可复用细节

50 的未下载状态沿用同一详情布局。

## 待验证

上传下载、权限、时间限制与认证结果需在产品中验证。
