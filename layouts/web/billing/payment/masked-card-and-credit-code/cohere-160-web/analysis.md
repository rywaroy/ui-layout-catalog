# 付款方式与账户额度兑换

Cohere，web，截图 160。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/2f2d7a71-7b1e-4f36-88f0-3945cb6ab62b.webp)

## 用途与归类

核对已保存卡信息并输入额度兑换码。billing → payment → masked-card-and-credit-code。

## 布局顺序

上部 → 左卡 → 右卡

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 上部 | Billing & Usage、Payment | 进入付款子页 | 由财务标签切换 |
| 左卡 | 遮蔽卡号、有效期、Change payment method、Delete | 维护付款方式 | 卡片视觉与操作 |
| 右卡 | Credits、输入兑换码 | 应用额度 | 与付款卡并排 |

## 可复用细节

付款方式与余额兑换以独立模块显示。

## 待验证

模型调用、权限、表单提交和计费结果需实机确认。
