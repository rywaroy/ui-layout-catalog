# 结账的配送、付款、小费和费用总计

Cornershop，iOS App，截图 67。H5 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/5eca0fc7-869f-41b0-88d2-99a724545f6d.webp)

## 用途与归类

确认送达信息、付款方式及时段后提交。commerce → checkout → grouped-delivery-payment-tip-and-cost。

## 布局顺序

配送区 → 店铺区 → 付款

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 配送区 | Delivery、地址地图、配送说明、Payment methods、Phone | 确认地址和付款联络方式 | 行入口围绕地址卡排列 |
| 店铺区 | 配送时间、Shopper tip、Contact-free delivery | 调整履约与给小费 | 为当前门店分组 |
| 付款 | 服务费、税、Check out with Apple Pay | 核对价格并付款 | 费用在主操作前，主动作靠底 |

## 可复用细节

80 下滚显示非接触交付、会员优惠和费用，81 打开自定义小费浮层。

## 待验证

截图支持页面布局，扣款、配送和账户操作结果待验证。
