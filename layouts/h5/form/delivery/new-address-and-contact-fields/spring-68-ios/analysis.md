# 配送地址与收件人新增表单

Spring，iOS App，截图 68。H5 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/133eb217-9302-477b-af4c-ebc8ca3eaeeb.webp)

## 用途与归类

创建地址并保存配送联系人。form → delivery → new-address-and-contact-fields。

## 布局顺序

上部 → 地址 → 动作

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 上部 | Add New Address、New Shipping Address | 定位任务 | 字段前 |
| 地址 | Full Name、Street Address、Apt/Unit、City、State、ZIP Code、Phone | 录入收件信息 | 长字段纵排，地区字段并排 |
| 动作 | Save Address | 保存地址 | 字段后全宽 |

## 可复用细节

此表单独立于银行卡账单地址。

## 待验证

实际购物、支付、返现和账户保存结果需实机确认。
