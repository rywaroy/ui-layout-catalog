# Payment Links

Stripe Web，web，截图 334。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/8ae66378-be62-42f5-8455-59debdec1884.webp)

## 用途与归类

通过状态筛选和链接列表查找收款链接。Management → PaymentLinks → StatusAndRows。

## 布局顺序

标题 → 左·目录 → 右·筛选 → 右·表格 → 右·动作

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 左·目录 | Payments / Payment Links | 从同组条目查找管理入口 | 各条目逐行排列 |
| 右·筛选 | Status / Created / Metadata | 切换选项、视图或检查设备 | 行内控件集中排列 |
| 右·表格 | Payment Links,Name,Status,URL,Created | 横向比较记录字段 | 表头与相应数据列对齐 |
| 右·动作 | Create payment link / Export | 操作当前页面或进入下一步 | 按钮聚集在下方或内容末端 |

## 可复用细节

各条目逐行排列。行内控件集中排列。表头与相应数据列对齐。按钮聚集在下方或内容末端。

## 待验证

HTML 使用静态表格、图表和预览。标识、账号、身份、卡号与端点使用空白或文字占位，编程区仅展示静态结构。实际付款、账户配置和回调行为待验证。
