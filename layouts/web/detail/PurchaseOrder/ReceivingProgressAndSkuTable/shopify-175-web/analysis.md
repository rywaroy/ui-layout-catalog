# Purchase order

Shopify Web，web，截图 175。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/0aa5f9ac-8ad5-4969-94af-295e0af65ad4.webp)

## 用途与归类

比较已收与未收库存以及订单行。Detail → PurchaseOrder → ReceivingProgressAndSkuTable。

## 布局顺序

标题 → 列表 → 比例 → 表格 → 动作

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 列表 | Supplier / Destination / Shipment details | 查阅条目或关联入口 | 相关条目逐行排列 |
| 比例 | Received / Remaining | 比较完成和未完成部分 | 用分段进度条归纳状态 |
| 表格 | Ordered products,Product,Supplier SKU,Received,Cost,Tax,Total | 跨行查询与比较字段 | 表头与各数据列对齐 |
| 动作 | Receive inventory | 进入下一步或执行当前操作 | 优先动作在同组按钮中突出 |

## 可复用细节

相关条目逐行排列。用分段进度条归纳状态。表头与各数据列对齐。优先动作在同组按钮中突出。

## 待验证

HTML 为静态布局参考。商品图、地图、图表、编辑器和表格数据采用静态示意，账号、地址、付款字段和认证资料留空。提交结果、滚动区边界及未显示内容待验证。
