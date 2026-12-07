# 分格验证码与收件提示

Yik Yak，iOS App，截图 6。H5 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/e52e4094-f5a9-4d88-99d9-0d42f0a662dd.webp)

## 用途与归类

输入短信验证码，必要时重新发送。auth → verification → code-slots-with-confirmation-and-delivery-notes。

## 布局顺序

页首 → 主卡 → 下段

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 页首 | Confirm Code、返回 | 确认验证步骤 | 统一顶栏 |
| 主卡 | Enter the code we texted you、六位数字格、Confirm | 输入并提交 | 验证码格等宽横排 |
| 下段 | 已发送至号码、匿名说明、重发 | 核对短信并恢复 | 说明卡独立排布 |

## 可复用细节

127 展示验证码错误状态。

## 待验证

位置权限、帖子状态与账户操作需在产品中核实。
