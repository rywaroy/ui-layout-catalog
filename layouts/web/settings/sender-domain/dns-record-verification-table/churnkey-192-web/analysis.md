# 发送域与 DNS 验证记录

Churnkey，web，截图 192。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/f5d266ce-8c49-4b77-acc3-5302df60b03b.webp)

## 用途与归类

添加邮件发送域并检查待验证的记录。settings → sender-domain → dns-record-verification-table。

## 布局顺序

发送域 → DNS 明细 → 添加

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 发送域 | Verified Sender Domains、Sender Domain、Status、Verify、Delete | 检查域名状态 | 列表上层每域一行 |
| DNS 明细 | Type、Host、Value、Status | 核对具体记录 | 在对应域下展开子表 |
| 添加 | Add Sender Domain、Begin Domain Verification | 发起验证 | 输入和按钮同行 |

## 可复用细节

185、191 为还没有域名或已开始输入的同页状态，样例替代所有原记录。

## 待验证

截图可确认结构，权限、发送、发布和数据统计行为待验证。
