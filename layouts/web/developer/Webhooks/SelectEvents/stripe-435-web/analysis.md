# Create an event destination

Stripe Web，web，截图 435。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/574bd6aa-4cce-435f-9712-94734fc8d2ce.webp)

## 用途与归类

从步骤栏进入来源选择并筛定事件集合。Developer → Webhooks → SelectEvents。

## 布局顺序

标题 → 左·目录 → 中·单选 → 中·选择 → 中·字段 → 中·多选 → 右·目录 → 动作

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 左·目录 | Select events / Choose destination type / Configure your endpoint | 从同组条目查找管理入口 | 各条目逐行排列 |
| 中·单选 | Your account / Connected accounts | 从互斥选项中选择 | 选项与对应单选控件逐项对齐 |
| 中·选择 | API version | 设置渠道、规则或筛选条件 | 每个条件有独立选择框 |
| 中·字段 | Search events | 填写、查找或发送内容 | 字段标签紧贴输入框 |
| 中·多选 | Account / Balance / Billing / Checkout | 逐项确认或切换设置 | 复选框与文字逐行对齐 |
| 右·目录 | Selected events | 从同组条目查找管理入口 | 各条目逐行排列 |
| 动作 | Continue | 操作当前页面或进入下一步 | 按钮聚集在下方或内容末端 |

## 可复用细节

各条目逐行排列。选项与对应单选控件逐项对齐。每个条件有独立选择框。字段标签紧贴输入框。复选框与文字逐行对齐。按钮聚集在下方或内容末端。

## 待验证

HTML 使用静态表格、图表和预览。标识、账号、身份、卡号与端点使用空白或文字占位，编程区仅展示静态结构。实际付款、账户配置和回调行为待验证。
