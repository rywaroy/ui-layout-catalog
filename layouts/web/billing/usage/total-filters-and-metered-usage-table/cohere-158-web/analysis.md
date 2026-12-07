# 用量合计、筛选与调用明细

Cohere，web，截图 158。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/b049d088-a92e-4c65-bc17-a81478e882cf.webp)

## 用途与归类

核对用量费用并按端点和时间筛选。billing → usage → total-filters-and-metered-usage-table。

## 布局顺序

上方 → 摘要 → 明细

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 上方 | Billing & Usage、Usage、Invoices、Spending Limit、Payment | 切换财务子页 | 顶端标签 |
| 摘要 | 总费用、更新日期、端点、日期范围 | 设置查看范围 | 总计和筛选同区 |
| 明细 | Endpoint、Model、Quantity、Unit、Total、Date | 查看计费条目 | 列式表格 |

## 可复用细节

161 和 162 展开相同时间范围控件并改变筛选结果。

## 待验证

模型调用、权限、表单提交和计费结果需实机确认。
