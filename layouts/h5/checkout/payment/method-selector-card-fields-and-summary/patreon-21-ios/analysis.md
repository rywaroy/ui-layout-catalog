# Payment details

Patreon iOS，iOS App 内嵌移动网页，截图 21。H5 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/7a56f86b-498d-4c52-8837-f2e8b4b089fe.webp)

## 用途与归类

选择付款方式并填写卡片和账单信息。checkout。

## 布局顺序

标题 → 分页 → 字段 → 字段 → 卡片

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 分页 | Apple Pay / Card / PayPal | 操作入口，点击结果待验证 | 标签一字排列，标记当前内容类别 |
| 字段 | Name on card / Card number / MM / YY / CVV | 截图可见区块 | 字段标签与输入框纵向配对 |
| 字段 | Country / State / Postcode | 截图可见区块 | 字段标签与输入框纵向配对 |
| 卡片 | Order summary / Monthly payment / Total due today | 截图可见区块 | 相关说明、数值和入口用同一边界归组 |

## 可复用细节

标签一字排列，标记当前内容类别。字段标签与输入框纵向配对。相关说明、数值和入口用同一边界归组。

## 待验证

HTML 使用通用样式，图片、头像和账户资料使用占位。付费、播放和账户操作待验证。
