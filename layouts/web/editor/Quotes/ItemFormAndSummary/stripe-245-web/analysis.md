# Edit quote

Stripe Web，web，截图 245。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/b49af24c-0f47-4e2c-b142-b1cc7d40da02.webp)

## 用途与归类

编辑报价客户、商品及到期项并实时核对摘要。Editor → Quotes → ItemFormAndSummary。

## 布局顺序

标题 → 左·字段 → 左·表格 → 左·长文 → 右·票据 → 动作

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 左·字段 | Customer / Expiration date / Subscription start date | 填写、查找或发送内容 | 字段标签紧贴输入框 |
| 左·表格 | Items,Product,Quantity,Total | 横向比较记录字段 | 表头与相应数据列对齐 |
| 左·长文 | Memo | 编辑帖子、简报或回复 | 多行正文与标签上下对齐 |
| 右·票据 | Summary / Subtotal / Discount / Total | 核对对外单据的内容 | 单据在独立纸张画幅内按阅读顺序编排 |
| 动作 | Finalize quote | 操作当前页面或进入下一步 | 按钮聚集在下方或内容末端 |

## 可复用细节

字段标签紧贴输入框。表头与相应数据列对齐。多行正文与标签上下对齐。单据在独立纸张画幅内按阅读顺序编排。按钮聚集在下方或内容末端。

## 待验证

HTML 使用静态表格、图表和预览。标识、账号、身份、卡号与端点使用空白或文字占位，编程区仅展示静态结构。实际付款、账户配置和回调行为待验证。
