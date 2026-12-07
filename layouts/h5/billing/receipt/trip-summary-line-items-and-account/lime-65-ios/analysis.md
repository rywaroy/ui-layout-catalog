# 分项行程收据

Lime，iOS App，截图 65。H5 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/db7bcef9-6247-4911-8919-c2fbb9fdab57.webp)

## 用途与归类

核对多车费用、税额、总计和账单信息。billing → receipt → trip-summary-line-items-and-account。

## 布局顺序

摘要 → 明细 → 附录

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 摘要 | Group Ride Receipt、开具时间、距离、时长 | 辨认账单归属 | 标题在前，统计并列 |
| 明细 | 乘客或车辆分项、VAT、Total | 核对应付金额 | 名称左对齐，金额靠右 |
| 附录 | Account details、商户地址、单号 | 查看凭证信息 | 分隔线后依次列出 |

## 可复用细节

付款人及商户字段使用匿名示例。

## 待验证

截图覆盖可见界面，定位、支付、设备调用及流程结果待验证。
