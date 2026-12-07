# 转账金额、来源、去向与频率表单

Marcus by Goldman Sachs，iOS App，截图 58。H5 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/62e5d7be-5a5a-43f0-938a-f510717d0b92.webp)

## 用途与归类

设置转账并核对可用余额和日期。form → transfer → amount-recurring-route-date-and-inline-error。

## 布局顺序

顶部 → 金额和频率 → 路径

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 顶部 | Transfer、返回和聊天入口 | 定位转账 | 表单前 |
| 金额和频率 | Amount、Recurring、金额超出提示 | 输入并发现错误 | 错误紧随金额 |
| 路径 | From、To、Date、可用余额提示、Continue | 选择来源去向及日期 | 分行控件并在底部继续 |

## 可复用细节

43、44、57 是同一表单的空值或填写状态。

## 待验证

实际账户授权、资金提交、文件载入与身份验证需实机确认。
