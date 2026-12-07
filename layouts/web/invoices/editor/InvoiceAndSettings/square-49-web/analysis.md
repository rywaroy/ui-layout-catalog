# New invoice

Square Web，web，截图 49。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/8ae2a2b2-64c3-4243-bfa7-adcb6db2f7e0.webp)

## 用途与归类

从主要编辑栏填写客户、账单项目和附件，同时检查右侧开票设置。Invoices → Editor → InvoiceAndSettings。

## 布局顺序

标题 → 左·字段 → 左·表格 → 左·列表 → 左·上传 → 左·字段 → 右·目录 → 右·多选 → 右·动作

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 左·字段 | Customer / Invoice title / Message | 填写、查找或发送内容 | 字段标签紧贴输入框 |
| 左·表格 | Line Items,Item,Quantity,Price,Total | 横向比较记录字段 | 表头与相应数据列对齐 |
| 左·列表 | Subtotal / Discount / Tax / Tip / Total | 按条目定位内容或选择渠道 | 相关条目逐行堆叠 |
| 左·上传 | Add attachment | 提供本地文件 | 上传区与说明放在同一内容单元 |
| 左·字段 | Custom field | 填写、查找或发送内容 | 字段标签紧贴输入框 |
| 右·目录 | Settings at a glance / Schedule / Accepted payment methods / Reminders / Shipping | 从同组条目查找管理入口 | 各条目逐行排列 |
| 右·多选 | Save customer card / Tipping | 逐项确认或切换设置 | 复选框与文字逐行对齐 |
| 右·动作 | Preview / Save as Draft / Send | 操作当前页面或进入下一步 | 按钮聚集在下方或内容末端 |

## 可复用细节

字段标签紧贴输入框。表头与相应数据列对齐。相关条目逐行堆叠。上传区与说明放在同一内容单元。各条目逐行排列。复选框与文字逐行对齐。按钮聚集在下方或内容末端。

## 待验证

HTML 使用静态表格、图表和预览。账号、身份、支付资料和验证码留空，二维码采用不可扫描的文字占位。
