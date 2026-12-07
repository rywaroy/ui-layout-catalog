# Add Payment Method

Chopt iOS，iOS App，截图 164。H5 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/16b4e811-d16d-4a24-8558-dec245b9498f.webp)

## 用途与归类

录入银行卡并保存默认支付方式。表单 → 新增银行卡 → 卡信息与安全说明。

## 布局顺序

标题 → 字段 → 并列 → 提示 → 底栏

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 字段 | Card number / Expiration date | 输入当前任务所需字段 | 每行先标签后输入框 |
| 并列 | CVV / Zip code | 填写数值与计量单位 | 两个短字段同列等宽排列 |
| 提示 | This card will be used as the default payment for your transactions. | 定位警示或输入错误 | 警示使用显色容器并紧邻受影响内容 |
| 底栏 | Confirm | 完成当前步骤或返回 | 操作区位于主内容之后，首项采用主要按钮 |

## 可复用细节

每行先标签后输入框。两个短字段同列等宽排列。警示使用显色容器并紧邻受影响内容。操作区位于主内容之后，首项采用主要按钮。

## 待验证

餐品图、地图和二维码用无外部依赖的示意元素；个人和支付信息使用省略或示例值。
