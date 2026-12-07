# 订单详情的状态、地图与费用分项

Cornershop，iOS App，截图 114。H5 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/eb71645b-5f8d-480f-87cd-8f2444d02da9.webp)

## 用途与归类

核对订单处理状态及配送、商品和费用。commerce → order-detail → status-delivery-map-and-cost-breakdown。

## 布局顺序

状态 → 履约 → 费用

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 状态 | Canceled、店铺名和更多 | 核对处理状态 | 状态条在主内容之前 |
| 履约 | Delivery、地址、地图、Scheduled、Products | 检查送达和商品 | 地址卡后接入口行 |
| 费用 | Shopper tip、店铺金额、Cornershop service | 核对各项费用 | 价款在下部逐行 |

## 可复用细节

100 为待配送订单打开取消操作表的截图。

## 待验证

截图支持页面布局，扣款、配送和账户操作结果待验证。
