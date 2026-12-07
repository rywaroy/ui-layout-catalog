# Events and logs

Stripe Web，web，截图 217。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/58396a4c-649a-4ca6-813c-ff0ffc7d158d.webp)

## 用途与归类

选择事件并在相邻代码区核对响应详情。Developer → Events → TimelineAndPayload。

## 布局顺序

标题 → 左·目录 → 中·列表 → 右·代码

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 左·目录 | Transactions / Events and logs | 从同组条目查找管理入口 | 各条目逐行排列 |
| 中·列表 | Payment succeeded / Payment intent created / Charge succeeded | 按条目定位内容或选择渠道 | 相关条目逐行堆叠 |
| 右·代码 | Event payload | 查阅查询、事件或输出的显示区域 | 等宽文本集中在独立区域 |

## 可复用细节

各条目逐行排列。相关条目逐行堆叠。等宽文本集中在独立区域。

## 待验证

HTML 使用静态表格、图表和预览。标识、账号、身份、卡号与端点使用空白或文字占位，编程区仅展示静态结构。实际付款、账户配置和回调行为待验证。
