# Invoice details

PayPal iOS，iOS App 内嵌移动网页，截图 156。H5 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/d2d760bf-5ab5-4fcb-b72d-c3cecf6a286e.webp)

## 用途与归类

查看账单明细、备注和 PDF 入口。invoices。

## 布局顺序

标题 → 列表 → 金额 → 引文 → 列表 → 链接

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 列表 | Invoice Number / Invoice Date / Due Date | 截图可见区块 | 相邻行共享对齐线 |
| 金额 | Subtotal and total | 截图可见区块 | 主要数值被放大并与说明分开 |
| 引文 | Seller note to customer | 截图可见区块 | 正文独立成块，可容纳多行段落 |
| 列表 | Bill to | 截图可见区块 | 相邻行共享对齐线 |
| 链接 | Download PDF | 操作入口，点击结果待验证 | 次要动作与主内容分开显示 |

## 可复用细节

相邻行共享对齐线。主要数值被放大并与说明分开。正文独立成块，可容纳多行段落。次要动作与主内容分开显示。

## 待验证

HTML 使用通用样式，图片、交易、金额和账户信息采用占位。仅验证页面骨架，付款、退款、提交及账户操作待验证。
