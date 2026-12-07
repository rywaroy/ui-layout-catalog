# Workbench · Events

Stripe Web，web，截图 428。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/b5638ae5-59ab-4748-81fc-46aafab53a19.webp)

## 用途与归类

检索事件并在详情栏读取发送状态和载荷。Developer → Events → ListAndPayload。

## 布局顺序

标题 → 左·字段 → 左·筛选 → 左·列表 → 右·目录 → 右·代码

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 左·字段 | Find event by ID | 填写、查找或发送内容 | 字段标签紧贴输入框 |
| 左·筛选 | Date / Event type / Status | 切换选项、视图或检查设备 | 行内控件集中排列 |
| 左·列表 | Sample event A / Sample event B / Sample event C | 按条目定位内容或选择渠道 | 相关条目逐行堆叠 |
| 右·目录 | Event details / Deliveries / Event data | 从同组条目查找管理入口 | 各条目逐行排列 |
| 右·代码 | Sample event payload | 查阅查询、事件或输出的显示区域 | 等宽文本集中在独立区域 |

## 可复用细节

字段标签紧贴输入框。行内控件集中排列。相关条目逐行堆叠。各条目逐行排列。等宽文本集中在独立区域。

## 待验证

HTML 使用静态表格、图表和预览。标识、账号、身份、卡号与端点使用空白或文字占位，编程区仅展示静态结构。实际付款、账户配置和回调行为待验证。
