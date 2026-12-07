# Create a payment

Stripe Web，web，截图 170。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/badbfc7d-961d-4e30-bacd-ff4bf4fb0dab.webp)

## 用途与归类

在单栏表单设置金额、客户及付款方式。Editor → Payments → AmountAndCardOptions。

## 布局顺序

标题 → 筛选 → 字段 → 单选 → 多选 → 动作

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 筛选 | One-time / Recurring | 切换选项、视图或检查设备 | 行内控件集中排列 |
| 字段 | Amount / Customer / Description / Statement Descriptor | 填写、查找或发送内容 | 字段标签紧贴输入框 |
| 单选 | Manually enter card information / Saved payment method | 从互斥选项中选择 | 选项与对应单选控件逐项对齐 |
| 多选 | Save card / Capture later / Add billing address | 逐项确认或切换设置 | 复选框与文字逐行对齐 |
| 动作 | Create payment | 操作当前页面或进入下一步 | 按钮聚集在下方或内容末端 |

## 可复用细节

行内控件集中排列。字段标签紧贴输入框。选项与对应单选控件逐项对齐。复选框与文字逐行对齐。按钮聚集在下方或内容末端。

## 待验证

HTML 使用静态表格、图表和预览。标识、账号、身份、卡号与端点使用空白或文字占位，编程区仅展示静态结构。实际付款、账户配置和回调行为待验证。
