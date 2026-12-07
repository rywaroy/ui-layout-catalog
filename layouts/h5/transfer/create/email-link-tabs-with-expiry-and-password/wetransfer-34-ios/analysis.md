# 邮件或链接传输表单与安全设置

WeTransfer，iOS App，截图 34。H5 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/1e335378-b128-47b6-82a4-52716d19b8c6.webp)

## 用途与归类

配置发送方式、消息、到期和密码后发起传输。transfer → create → email-link-tabs-with-expiry-and-password。

## 布局顺序

顶部 → 字段区 → 配置区

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 顶部 | Create a transfer、Send as email、Get a link | 选择传输方式 | 分段标签在标题下 |
| 字段区 | Email、Title、Message | 指定收件人与内容 | 单列输入 |
| 配置区 | Expiration date、Add password、Transfer | 设到期和访问密码后提交 | 行级设置之后放主按钮 |

## 可复用细节

链接方式省去收件人，配置区仍沿用同一结构。

## 待验证

上传下载、权限、时间限制与认证结果需在产品中验证。
