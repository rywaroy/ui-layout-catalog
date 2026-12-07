# 购物车的商家分组与结账

Cornershop，iOS App，截图 61。H5 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/3d6dc2ec-b1ca-4dab-9c1b-2a43763ba5dd.webp)

## 用途与归类

核对不同来源的商品数量及配送费用后结账。commerce → cart → store-grouped-items-and-checkout。

## 布局顺序

清单定位 → 商品和费用 → 结账

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 清单定位 | Cart、Edit、Done、购物清单及地址 | 确认购物对象及送达地址 | 信息位于条目上 |
| 商品和费用 | 门店、商品名、数量、价格、Delivery | 检查条目和费用 | 按商家聚合，数量最左 |
| 结账 | Go to checkout | 进入结算 | 通宽底部主动作 |

## 可复用细节

37 是尚无商品的购物车空态。

## 待验证

截图支持页面布局，扣款、配送和账户操作结果待验证。
