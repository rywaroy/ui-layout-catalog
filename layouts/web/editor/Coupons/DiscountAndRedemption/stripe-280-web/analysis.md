# Create coupon

Stripe Web，web，截图 280。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/2df37a03-4228-41f8-b846-af500b881be5.webp)

## 用途与归类

填写优惠名称、折扣规则和兑换限制。Editor → Coupons → DiscountAndRedemption。

## 布局顺序

标题 → 左·目录 → 右·字段 → 右·单选 → 右·选择 → 右·多选 → 右·动作

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 左·目录 | Product catalogue / Coupons | 从同组条目查找管理入口 | 各条目逐行排列 |
| 右·字段 | Name / ID / Percentage off / Redemption limit | 填写、查找或发送内容 | 字段标签紧贴输入框 |
| 右·单选 | Percentage discount / Fixed amount discount | 从互斥选项中选择 | 选项与对应单选控件逐项对齐 |
| 右·选择 | Duration | 设置渠道、规则或筛选条件 | 每个条件有独立选择框 |
| 右·多选 | Apply to specific products / Limit redemptions / Use customer-facing coupon codes | 逐项确认或切换设置 | 复选框与文字逐行对齐 |
| 右·动作 | Create coupon | 操作当前页面或进入下一步 | 按钮聚集在下方或内容末端 |

## 可复用细节

各条目逐行排列。字段标签紧贴输入框。选项与对应单选控件逐项对齐。每个条件有独立选择框。复选框与文字逐行对齐。按钮聚集在下方或内容末端。

## 待验证

HTML 使用静态表格、图表和预览。标识、账号、身份、卡号与端点使用空白或文字占位，编程区仅展示静态结构。实际付款、账户配置和回调行为待验证。
