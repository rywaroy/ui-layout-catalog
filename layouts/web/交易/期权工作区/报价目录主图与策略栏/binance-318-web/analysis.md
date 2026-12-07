# Options Workspace

Binance Web，web，截图 318。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/17bf3999-c061-48d0-905b-4fe428a727ba.webp)

## 用途与归类

查看期权行情和策略挂单区域。交易 → 期权工作区 → 报价目录主图与策略栏。

## 布局顺序

盘口在左，图表及订单表单居中，右侧是市场、策略或交易记录。 画面包括盘口（Options Market）、蜡烛（BTC/USDT Price）、摘要（Strategy Overview）、列表（Running）。

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 盘口 | Options Market | 查看卖盘和买盘报价 | 密集价格、数量和总量列置于图表左侧 |
| 蜡烛 | BTC/USDT Price | 查看各时段开收盘价格 | 价格图在上，成交量图在下，共用时间轴 |
| 摘要 | Strategy Overview | 阅读状态或说明 | 独立容器划开摘要与操作 |
| 列表 | Running、History、Asset | 浏览对应记录或说明 | 同类条目沿同一列堆叠 |

## 可复用细节

三栏交易台中，Options Market提供本页定位，Running位于对应内容区。密集价格、数量和总量列置于图表左侧。价格图在上，成交量图在下，共用时间轴。独立容器划开摘要与操作。

## 待验证

截图仅支持可见布局。HTML 使用示例行情、身份字段、图表和不可扫描的码图占位。后续交易、保存和反馈行为待验证。
