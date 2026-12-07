# Create appointment

Square Web，web，截图 255。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/1fc6e8e1-1c3e-43d4-829a-e1a5c339f2e8.webp)

## 用途与归类

填写客户、预约时间和服务，同时核对客户资料。Appointments → Create → BookingWithClientPane。

## 布局顺序

标题 → 左·选择 → 左·字段 → 左·表格 → 左·动作 → 右·目录

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 左·选择 | Event type | 设置渠道、规则或筛选条件 | 每个条件有独立选择框 |
| 左·字段 | Client name / Email / Phone / Date and Time / Appointment notes | 填写、查找或发送内容 | 字段标签紧贴输入框 |
| 左·表格 | Services,Service,Duration,Amount | 横向比较记录字段 | 表头与相应数据列对齐 |
| 左·动作 | Add service / Save | 操作当前页面或进入下一步 | 按钮聚集在下方或内容末端 |
| 右·目录 | Client notes / Cards on file / Appointment history | 从同组条目查找管理入口 | 各条目逐行排列 |

## 可复用细节

每个条件有独立选择框。字段标签紧贴输入框。表头与相应数据列对齐。按钮聚集在下方或内容末端。各条目逐行排列。

## 待验证

HTML 使用静态表格、图表和预览。账号、身份、支付资料和验证码留空，二维码采用不可扫描的文字占位。
