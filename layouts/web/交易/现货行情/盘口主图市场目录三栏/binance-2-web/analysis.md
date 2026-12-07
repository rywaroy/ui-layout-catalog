# Spot Trading

Binance Web，web，截图 2。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/4545d881-bc52-49ba-826f-8fca837e909b.webp)

## 用途与归类

并排比较盘口、趋势和市场并填写订单。交易 → 现货行情 → 盘口主图市场目录三栏。

## 布局顺序

盘口在左，图表及订单表单居中，右侧是市场、策略或交易记录。 画面包括盘口（Order Book）、蜡烛（Price and Volume）、表格（Market）、表单（Limit）、列表（Open Orders）。

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 盘口 | Order Book | 查看卖盘和买盘报价 | 密集价格、数量和总量列置于图表左侧 |
| 蜡烛 | Price and Volume | 查看各时段开收盘价格 | 价格图在上，成交量图在下，共用时间轴 |
| 表格 | Market、Price、Change | 扫描字段和记录 | 表头与数据列保持对应 |
| 表单 | Limit、Price、Amount、Total | 按字段标签逐项输入 | 标签在上，控件沿同一列对齐 |
| 列表 | Open Orders、Order History、Trade History | 浏览对应记录或说明 | 同类条目沿同一列堆叠 |

## 可复用细节

三栏交易台中，Order Book提供本页定位，Open Orders位于对应内容区。密集价格、数量和总量列置于图表左侧。价格图在上，成交量图在下，共用时间轴。表头与数据列保持对应。

## 待验证

截图仅支持可见布局。HTML 使用示例行情、身份字段、图表和不可扫描的码图占位。后续交易、保存和反馈行为待验证。
