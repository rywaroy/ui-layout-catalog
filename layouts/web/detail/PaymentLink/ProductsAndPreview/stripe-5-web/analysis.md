# Payment link details

Stripe Web，web，截图 5。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/81ea5efa-40fb-44d8-9c08-7c50125f09c4.webp)

## 用途与归类

检查链接对应商品、支付方式和右侧预览。Detail → PaymentLink → ProductsAndPreview。

## 布局顺序

标题 → 左·目录 → 中·导航 → 中·表格 → 中·列表 → 右·目录 → 右·界面预览

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 左·目录 | Payments / Payment Links / Transactions | 从同组条目查找管理入口 | 各条目逐行排列 |
| 中·导航 | Overview / Payments and analytics | 切换模块 | 导航标签集中排列 |
| 中·表格 | Products,Product,Price,Quantity | 横向比较记录字段 | 表头与相应数据列对齐 |
| 中·列表 | Payment methods / Details | 按条目定位内容或选择渠道 | 相关条目逐行堆叠 |
| 右·目录 | Tips for using your link / Share your link | 从同组条目查找管理入口 | 各条目逐行排列 |
| 右·界面预览 | Checkout preview | 核对预览区域的内容 | 独立画幅保留预览与设置之间的对照关系 |

## 可复用细节

各条目逐行排列。导航标签集中排列。表头与相应数据列对齐。相关条目逐行堆叠。独立画幅保留预览与设置之间的对照关系。

## 待验证

HTML 使用静态表格、图表和预览。标识、账号、身份、卡号与端点使用空白或文字占位，编程区仅展示静态结构。实际付款、账户配置和回调行为待验证。
