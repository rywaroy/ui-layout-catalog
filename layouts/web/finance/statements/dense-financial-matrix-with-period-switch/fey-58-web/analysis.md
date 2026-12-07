# 财务科目矩阵与报告期间切换

Fey，web，截图 58。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/d3230041-929c-4256-a032-2dc1c62b02cd.webp)

## 用途与归类

在不同报表中比较各期关键科目。finance → statements → dense-financial-matrix-with-period-switch。

## 布局顺序

顶部 → 中央 → 下部

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 顶部 | Financials、Income Statement、Balance Sheet、Cash Flow | 切换报表主题 | 选项靠标题旁 |
| 中央 | 科目、季度或年份、数字单元格 | 对照期间变化 | 首列为指标，其余列并排 |
| 下部 | Quarterly、Annual | 设置报告周期 | 周期切换独立于矩阵 |

## 可复用细节

59、64 切换报表和列的显示状态。

## 待验证

行情、账户连接、计费及实时状态需在产品中核实。
