# Plans & Billing

Clay，web，截图 244。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/ddd4fede-fec0-4d1c-aed0-4721b89f28da.webp)

## 用途与归类

核查试用进度、扣费安排与账单记录。billing → trial-and-invoice-overview。

## 布局顺序

套餐摘要 → 扣款信息 → 账单列表

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 套餐摘要 | Free Trial、剩余时间及额度、Change plan | 查看或改套餐 | 宽进度条 |
| 扣款信息 | 下次扣款、Billing email、Update credit card、Update email | 更新账单资料 | 文字摘要后接链接 |
| 账单列表 | Date、Amount、Status、空提示 | 查看记录 | 共享主栏宽度 |

## 可复用细节

订阅状态与后台账单同页排列，进度摘要在账单工具之前。

## 待验证

截图覆盖可见界面。异步执行、权限和跳转行为待验证。
