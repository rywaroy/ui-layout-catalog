# Monthly revenue report

Stripe Web，web，截图 414。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/38f9a4a0-5b08-414b-b23a-5688a20fb2b4.webp)

## 用途与归类

在模板目录旁检查查询编辑区和结果表。Developer → Reporting → QueryAndResults。

## 布局顺序

标题 → 左·目录 → 右·代码 → 右·表格 → 右·动作

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 左·目录 | Templates / Daily activity / Gross volume / Failed payments / Monthly summary | 从同组条目查找管理入口 | 各条目逐行排列 |
| 右·代码 | Report query | 查阅查询、事件或输出的显示区域 | 等宽文本集中在独立区域 |
| 右·表格 | Result,Month,Currency,Revenue | 横向比较记录字段 | 表头与相应数据列对齐 |
| 右·动作 | Run / Download CSV | 操作当前页面或进入下一步 | 按钮聚集在下方或内容末端 |

## 可复用细节

各条目逐行排列。等宽文本集中在独立区域。表头与相应数据列对齐。按钮聚集在下方或内容末端。

## 待验证

HTML 使用静态表格、图表和预览。标识、账号、身份、卡号与端点使用空白或文字占位，编程区仅展示静态结构。实际付款、账户配置和回调行为待验证。
