# 资产转移：数量、收款地址和费用

Dharma，iOS App，截图 90。H5 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/386d9a4b-c8c2-45d9-a679-ca7a1358911e.webp)

## 用途与归类

填写转移资产、金额及目标地址并预览。wallet → transfer → asset-amount-destination-and-fee-fields。

## 布局顺序

上部 → 目标 → 末端

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 上部 | Transfer、资产选择、数量 | 确定转出内容 | 资产和数值并排 |
| 目标 | Ethereum Address、Paste | 指定收款方 | 地址长输入独占一行 |
| 末端 | 费用选项、Preview Action | 核对费用并预览 | 费用后是主键 |

## 可复用细节

收款地址是单独控制，位置在资产数量与费用选项之间。

## 待验证

截图之外的验证、链上执行、定价和账户行为待验证。预览金额及身份均为示例。
