# 配送地址输入与候选列表

Gopuff，iOS App，截图 21。H5 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/d8f1b180-78bf-4fdb-88f3-a7d183fd4e46.webp)

## 用途与归类

键入地址并从候选中选择地点。location → address-lookup → query-current-location-and-suggestions。

## 布局顺序

题头 → 搜索区 → 底部

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 题头 | Where are you?、配送位置说明 | 确认地址用途 | 左对齐大标题 |
| 搜索区 | Address、Get current location、建议地址 | 选择或定位 | 地点图标、主地址和次行城市构成候选 |
| 底部 | Save address | 保存 | 列表之后全宽按钮 |

## 可复用细节

20 为空输入态；候选由输入触发，仍可使用当前位置。

## 待验证

截图之外的地址匹配、库存、优惠和支付行为待验证。
