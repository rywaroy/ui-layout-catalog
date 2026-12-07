# 银行卡资料和账单地址复用

Moda Operandi，iOS App，截图 61。H5 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/6faa94ee-b692-4c0b-88b1-bcadf2a2d05b.webp)

## 用途与归类

新增银行卡并选择账单地址。form → payment → card-fields-and-existing-address-toggle。

## 布局顺序

顶部 → 主体 → 下部

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 顶部 | Add Payment Method、返回 | 定位支付表单 | 标题居中 |
| 主体 | Credit Card Information、Full Name、Card Number、Expiration Date、CVV | 录入银行卡资料 | 字段按行排列 |
| 下部 | Billing Address、Use Existing Address、Save | 应用已有地址并保存 | 独立分区与底部按钮 |

## 可复用细节

账单地址和信用卡输入不是同一组。

## 待验证

截图之外的交互、业务校验和响应式行为待验证。
