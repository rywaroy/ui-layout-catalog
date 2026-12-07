# 配送地址长表单及随行订单摘要

Farfetch，web，截图 71。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/9e9333c7-d851-4977-aec2-7f056315aa2c.webp)

## 用途与归类

补充送货地址、联系人和电话后进入付款。commerce → checkout → delivery-address-form-with-sticky-summary。

## 布局顺序

顶部 → 左栏 → 右栏

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 顶部 | Secure checkout、Delivery、Payment、Review | 识别当前环节 | 横向步骤条 |
| 左栏 | Add your delivery address、姓名、国家、地址、城市、地区、邮编、电话 | 填写配送信息 | 字段按语义分行，同类字段并排 |
| 右栏 | Summary、Save and Continue | 核对金额并保存 | 摘要独立且保持可见 |

## 可复用细节

73、74 为已填和下滚状态。

## 待验证

实际库存、支付、物流和账户变更需在产品中验证。
