# Encryption and keys

Proton Web，web，截图 321。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/cb115973-9b5d-455f-8231-b7a8c276c339.webp)

## 用途与归类

查看应用和账户密钥的状态及导出入口。设置 → 加密 → 密钥列表。

## 布局顺序

左侧应用导航 → 标题 → 多选 → 选项 → 卡片 → 表格 → 卡片 → 链接

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 多选 | Sign external messages / Attach public key | 截图可见区块或操作 | 勾选项与对应标签同行 |
| 选项 | Default PGP scheme | 截图可见区块或操作 | 设置字段标签和当前值同行 |
| 卡片 | Email encryption keys | 截图可见区块或操作 | 相关说明、数值和入口用同一边界归组 |
| 表格 | Fingerprint,Key type,Status,Actions / ••••,ECC,Active,Export public key / ••••,ECC,Inactive,Export public key | 截图可见区块或操作 | 表头与文件或策略值逐列对齐 |
| 卡片 | Account keys | 截图可见区块或操作 | 相关说明、数值和入口用同一边界归组 |
| 链接 | Generate key | 截图可见区块或操作 | 次要动作与主内容分开显示 |

## 可复用细节

勾选项与对应标签同行。设置字段标签和当前值同行。相关说明、数值和入口用同一边界归组。表头与文件或策略值逐列对齐。次要动作与主内容分开显示。

## 待验证

HTML 使用通用样式，凭据、账号、邮件、图片及验证素材采用示意数据。发送、账号操作、日程、同步和支付行为待验证。
