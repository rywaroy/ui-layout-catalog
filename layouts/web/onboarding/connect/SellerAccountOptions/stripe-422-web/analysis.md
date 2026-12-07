# Where will sellers create their account?

Stripe Web，web，截图 422。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/026c1cf9-4976-4b66-84f2-5df6215ba43b.webp)

## 用途与归类

在配置步骤中选择卖家开户界面。Onboarding → Connect → SellerAccountOptions。

## 布局顺序

标题 → 左·目录 → 右·单选 → 右·动作

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 左·目录 | Funds flow / Account creation / Account management / Summary | 从同组条目查找管理入口 | 各条目逐行排列 |
| 右·单选 | Onboarding hosted by Stripe / Embedded onboarding components | 从互斥选项中选择 | 选项与对应单选控件逐项对齐 |
| 右·动作 | Back / Continue | 操作当前页面或进入下一步 | 按钮聚集在下方或内容末端 |

## 可复用细节

各条目逐行排列。选项与对应单选控件逐项对齐。按钮聚集在下方或内容末端。

## 待验证

HTML 使用静态表格、图表和预览。标识、账号、身份、卡号与端点使用空白或文字占位，编程区仅展示静态结构。实际付款、账户配置和回调行为待验证。
