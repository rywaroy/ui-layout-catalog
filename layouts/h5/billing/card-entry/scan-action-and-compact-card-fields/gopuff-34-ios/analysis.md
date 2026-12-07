# 新卡录入：扫描入口和紧凑字段

Gopuff，iOS App，截图 34。H5 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/00bbf20b-876e-4ef5-9690-494fae10378e.webp)

## 用途与归类

添加一张付款卡。billing → card-entry → scan-action-and-compact-card-fields。

## 布局顺序

标题栏 → 字段 → 底部

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 标题栏 | Add new card、Scan Card | 输入或扫描 | 附加动作在右上 |
| 字段 | Card number、MM/YY、CVV、Zip | 填写卡信息 | 长字段独占行，两个短字段并排 |
| 底部 | Confirm new card | 保存 | 通宽动作贴底 |

## 可复用细节

到期与安全码并排，卡号和邮编通栏。

## 待验证

截图之外的地址匹配、库存、优惠和支付行为待验证。
