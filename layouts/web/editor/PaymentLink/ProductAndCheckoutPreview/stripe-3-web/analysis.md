# Create a payment link

Stripe Web，web，截图 3。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/82fafbe5-3ebe-424b-b57b-ef69f48d64c0.webp)

## 用途与归类

一边填写付款项目和币种，一边检查结账呈现。Editor → PaymentLink → ProductAndCheckoutPreview。

## 布局顺序

标题 → 左·选择 → 左·字段 → 左·上传 → 左·多选 → 右·界面预览 → 右·票据 → 动作

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 左·选择 | Select type / Currency | 设置渠道、规则或筛选条件 | 每个条件有独立选择框 |
| 左·字段 | Title / Description / Price | 填写、查找或发送内容 | 字段标签紧贴输入框 |
| 左·上传 | Image | 提供本地文件 | 上传区与说明放在同一内容单元 |
| 左·多选 | Customer chooses amount | 逐项确认或切换设置 | 复选框与文字逐行对齐 |
| 右·界面预览 | Checkout preview | 核对预览区域的内容 | 独立画幅保留预览与设置之间的对照关系 |
| 右·票据 | Payment preview / Product / Amount / Payment method | 核对对外单据的内容 | 单据在独立纸张画幅内按阅读顺序编排 |
| 动作 | Create link | 操作当前页面或进入下一步 | 按钮聚集在下方或内容末端 |

## 可复用细节

每个条件有独立选择框。字段标签紧贴输入框。上传区与说明放在同一内容单元。复选框与文字逐行对齐。独立画幅保留预览与设置之间的对照关系。单据在独立纸张画幅内按阅读顺序编排。按钮聚集在下方或内容末端。

## 待验证

HTML 使用静态表格、图表和预览。标识、账号、身份、卡号与端点使用空白或文字占位，编程区仅展示静态结构。实际付款、账户配置和回调行为待验证。
