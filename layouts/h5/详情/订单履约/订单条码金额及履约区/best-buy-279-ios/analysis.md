# Order Details

Best Buy iOS，iOS App，截图 279。H5 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/8977cc69-e9e8-4cb0-a6d0-8833d4d64930.webp)

## 用途与归类

核对订单、付款方式与到店取货安排。详情 → 订单履约 → 订单条码金额及履约区。

## 布局顺序

顶部标题 → 摘要 → 条码 → 摘要 → 列表

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 摘要 | Purchase date,Mar 14 / Order number,Example order | 核对内容属性及状态 | 字段与值左右对齐 |
| 条码 | Order barcode | 定位订单的机读区 | 条码居中并与订单字段相邻 |
| 摘要 | Product Total,$12.99 / Sales Tax,$1.01 / Order Total,$14.00 / Payment Method,Visa ending 0000 | 核对内容属性及状态 | 字段与值左右对齐 |
| 列表 | Store Pickup / Make Pickup Changes / Cancel & Support Options | 浏览条目和目的地 | 沿纵轴各占一行 |

## 可复用细节

字段与值左右对齐。条码居中并与订单字段相邻。沿纵轴各占一行。

## 待验证

根据 iOS 截图提取可见结构。HTML 的媒体与地图为占位，身份、价格和订单信息采用示例。权限请求、跳转结果及固定区滚动行为待验证。
