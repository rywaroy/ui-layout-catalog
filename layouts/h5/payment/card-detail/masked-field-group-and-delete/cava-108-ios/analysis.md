# 银行卡详情与移除入口

CAVA，iOS App，截图 108。H5 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/2077ac4e-23fb-49c6-9b41-ee1c90f79e21.webp)

## 用途与归类

查看已有银行卡字段或发起移除。payment → card-detail → masked-field-group-and-delete。

## 布局顺序

字段 → 移除

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 字段 | Card detail、Card number、Expiration、CVV、ZIP code | 查看或更新现有信息 | 保留字段标签，值使用空输入 |
| 移除 | Delete card | 发起移除操作 | 独立操作在表单后 |

## 可复用细节

109 是删除确认弹窗。预览不复述任何卡信息。

## 待验证

截图支持可见布局，门店可用性、金额、积分、付款和保存结果待验证。
