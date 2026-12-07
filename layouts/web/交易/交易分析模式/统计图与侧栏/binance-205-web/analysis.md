# Trading Data

Binance Web，web，截图 205。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/6db645a1-c49c-4b26-8953-5cde702a49ac.webp)

## 用途与归类

在交易工作区查看交易分布指标。交易 → 交易分析模式 → 统计图与侧栏。

## 布局顺序

盘口在左，图表及订单表单居中，右侧是市场、策略或交易记录。 画面包括盘口（Order Book）、图环（Taker Buy Sell Volume）、表格（Market）、表单（Limit）。

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 盘口 | Order Book | 查看卖盘和买盘报价 | 密集价格、数量和总量列置于图表左侧 |
| 图环 | Taker Buy Sell Volume | 查看各项占比 | 图例紧邻圆环 |
| 表格 | Market、Price、Change | 扫描字段和记录 | 表头与数据列保持对应 |
| 表单 | Limit、Price、Amount | 按字段标签逐项输入 | 标签在上，控件沿同一列对齐 |

## 可复用细节

三栏交易台中，Order Book提供本页定位，Limit位于对应内容区。密集价格、数量和总量列置于图表左侧。图例紧邻圆环。表头与数据列保持对应。

## 待验证

截图仅支持可见布局。HTML 使用示例行情、身份字段、图表和不可扫描的码图占位。后续交易、保存和反馈行为待验证。
