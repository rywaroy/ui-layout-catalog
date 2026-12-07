# 银行卡和账单地址表单

Spring，iOS App，截图 60。H5 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/b9e1c6af-8ac9-4817-b619-aa4f7643a408.webp)

## 用途与归类

录入银行卡、持卡人和账单地址。form → payment → card-and-billing-address。

## 布局顺序

页头 → 卡片资料 → 账单地址

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 页头 | Add New Card、返回 | 定位表单 | 在内容之前 |
| 卡片资料 | Enter Card Number、MM/YY、CVC、Full Name | 填写付款凭据 | 主字段后接并排日期与验证码 |
| 账单地址 | 姓名、街道、公寓、城市州邮编、Phone、Save Card | 核对账单信息并保存 | 表单下固定按钮 |

## 可复用细节

卡信息段和账单地址段分别分组。

## 待验证

实际购物、支付、返现和账户保存结果需实机确认。
