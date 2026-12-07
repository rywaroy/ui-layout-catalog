# 转账提交前的金额与账户核对

Oportun，iOS App，截图 36。H5 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/7a9c6a28-d1d3-446c-8681-36cada26af3f.webp)

## 用途与归类

核对金额、资金路径及到账说明。confirmation → transfer → amount-route-and-submit。

## 布局顺序

头部 → 明细 → 结算

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 头部 | Review transfer、Cancel | 返回或退出确认 | 最上缘 |
| 明细 | 金额、From、银行账户、To、Gifts | 核对转账参数 | 金额突出，账户上下排列 |
| 结算 | 一次性授权、预计工作日、Make transfer | 确认提交 | 底部固定主按钮 |

## 可复用细节

此步骤处于发起转账之前。

## 待验证

真实资金、协议提交、账户与设备授权结果需通过实机确认。
