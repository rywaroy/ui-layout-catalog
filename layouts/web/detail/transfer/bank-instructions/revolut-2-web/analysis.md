# 银行转账充值信息

Revolut，桌面画面（队列来源标为 ios），截图 2。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/b75e2237-8297-4671-8285-6468c30e7997.webp)

## 用途与归类

查阅收款字段和适用转账要求。detail → transfer → bank-instructions。

## 布局顺序

顶部 → 资料卡 → 限制区 → 底部

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 顶部 | 返回、Add money with Bank transfer | 说明操作方式 | 位于资料前 |
| 资料卡 | Beneficiary、Account、Bank name、复制图标 | 复制转账信息 | 各字段一行 |
| 限制区 | 本地账户、FAST、限额等 | 核对条件 | 在字段后逐条列出 |
| 底部 | Done | 结束查看 | 固定主按钮 |

## 可复用细节

字段可复制，转账条件不混入收款值。

## 待验证

截图外的联动和实际提交状态待验证。
