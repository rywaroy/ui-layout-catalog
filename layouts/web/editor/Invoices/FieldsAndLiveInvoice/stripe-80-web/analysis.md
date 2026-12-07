# Create invoice

Stripe Web，web，截图 80。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/94e1eca5-dc80-4f36-a856-66a63e102670.webp)

## 用途与归类

在录入客户、币种和付款设置时检查票据预览。Editor → Invoices → FieldsAndLiveInvoice。

## 布局顺序

标题 → 左·字段 → 左·选择 → 左·表格 → 左·单选 → 右·导航 → 右·票据 → 动作

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 左·字段 | Customer | 填写、查找或发送内容 | 字段标签紧贴输入框 |
| 左·选择 | Currency | 设置渠道、规则或筛选条件 | 每个条件有独立选择框 |
| 左·表格 | Items,Item,Qty,Price | 横向比较记录字段 | 表头与相应数据列对齐 |
| 左·单选 | Request payment / Charge automatically | 从互斥选项中选择 | 选项与对应单选控件逐项对齐 |
| 右·导航 | Invoice PDF / Email / Hosted Invoice Page | 切换模块 | 导航标签集中排列 |
| 右·票据 | Invoice / Bill to / Line items / Amount due | 核对对外单据的内容 | 单据在独立纸张画幅内按阅读顺序编排 |
| 动作 | Review invoice | 操作当前页面或进入下一步 | 按钮聚集在下方或内容末端 |

## 可复用细节

字段标签紧贴输入框。每个条件有独立选择框。表头与相应数据列对齐。选项与对应单选控件逐项对齐。导航标签集中排列。单据在独立纸张画幅内按阅读顺序编排。按钮聚集在下方或内容末端。

## 待验证

HTML 使用静态表格、图表和预览。标识、账号、身份、卡号与端点使用空白或文字占位，编程区仅展示静态结构。实际付款、账户配置和回调行为待验证。
