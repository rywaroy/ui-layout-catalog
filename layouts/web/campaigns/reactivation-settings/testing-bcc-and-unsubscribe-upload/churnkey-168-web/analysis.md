# 召回测试、密送和退订名单

Churnkey，web，截图 168。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/45551165-627d-41ec-b078-e5e3ca8cbcfb.webp)

## 用途与归类

模拟召回邮件并上传排除某些地址的退订名单。campaigns → reactivation-settings → testing-bcc-and-unsubscribe-upload。

## 布局顺序

模拟 → 密送和退订

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 模拟 | Reactivation Testing、Canceled Stripe Subscription ID、Test/Live、Generate Link | 预览客户流程 | 输入和切换控件同行 |
| 密送和退订 | BCC Reactivation Emails、Unsubscribe List、Select CSV File | 管理内部抄送与退订 | 每项独立卡 |

## 可复用细节

170 是上传名单成功后的提示状态。

## 待验证

截图可确认结构，权限、发送、发布和数据统计行为待验证。
