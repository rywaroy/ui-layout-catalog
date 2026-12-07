# 购物袋商品数量与结账汇总

Moda Operandi，iOS App，截图 53。H5 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/6748e759-14a4-4ebb-bd14-7fd8941dea03.webp)

## 用途与归类

调整购物袋条目并核对总价。commerce → cart → item-rows-with-stepper-and-checkout-summary。

## 布局顺序

顶部 → 主体 → 下部

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 顶部 | Close、Shopping Bag、Saved Items | 关闭或在购物袋与暂存间切换 | 标题下并排标签 |
| 主体 | 商品图、款名、颜色、尺码、金额、数量、Remove、Save for Later | 维护商品 | 每个条目先图文后数量和操作 |
| 下部 | Promo Code、Order Total、Checkout、Apple Pay | 应用代码和结账 | 总计区与底部支付按钮分离 |

## 可复用细节

51 是空购物袋，54、56 为下滚至结账金额与优惠错误。

## 待验证

截图之外的交互、业务校验和响应式行为待验证。
