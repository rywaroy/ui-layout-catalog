# 方案、支付方式及账单资料分区

Render，web，截图 147。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/de037deb-e4da-4e9a-80dc-3da528326d8d.webp)

## 用途与归类

核对方案并管理付费信息和账单联系人。account → billing → plan-payment-and-billing-details-sections。

## 布局顺序

左侧 → 主栏 → 右侧

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 左侧 | Billing 和工作区导航 | 进入付费区域 | 共用框架 |
| 主栏 | Plan、Payment Method、Billing Information | 查看订阅和账单资料 | 分节卡逐段排列 |
| 右侧 | Plan、Payment Method 等 | 跳转到各组 | 窄列目录保持当前结构 |

## 可复用细节

156、158 为相邻的退出和确认弹窗。

## 待验证

配置提交、构建状态、权限和计费需在产品中核实。
