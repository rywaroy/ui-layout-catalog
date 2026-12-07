# Add an account for payouts

Stripe Web，web，截图 19。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/1aa30967-6513-4bb5-ac01-6c8be1e65037.webp)

## 用途与归类

在开户步骤旁录入银行字段并选择付款周期。Onboarding → Payouts → BankAndSchedule。

## 布局顺序

标题 → 左·目录 → 右·字段 → 右·选择 → 右·单选 → 右·动作

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 左·目录 | Verify your business / Add your bank / Secure your account / Add extras / Review | 从同组条目查找管理入口 | 各条目逐行排列 |
| 右·字段 | Bank account number / Confirm bank account number | 填写、查找或发送内容 | 字段标签紧贴输入框 |
| 右·选择 | Choose your bank | 设置渠道、规则或筛选条件 | 每个条件有独立选择框 |
| 右·单选 | Automatic every day / Manual | 从互斥选项中选择 | 选项与对应单选控件逐项对齐 |
| 右·动作 | Continue | 操作当前页面或进入下一步 | 按钮聚集在下方或内容末端 |

## 可复用细节

各条目逐行排列。字段标签紧贴输入框。每个条件有独立选择框。选项与对应单选控件逐项对齐。按钮聚集在下方或内容末端。

## 待验证

HTML 使用静态表格、图表和预览。标识、账号、身份、卡号与端点使用空白或文字占位，编程区仅展示静态结构。实际付款、账户配置和回调行为待验证。
