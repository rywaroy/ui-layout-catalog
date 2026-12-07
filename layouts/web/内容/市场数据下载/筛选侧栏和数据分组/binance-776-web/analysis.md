# Historical Market Data

Binance Web，web，截图 776。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/a275588a-ebc0-41a2-a2a3-73fb6a57c4ab.webp)

## 用途与归类

按市场类型查找数据类别与下载入口。内容 → 市场数据下载 → 筛选侧栏和数据分组。

## 布局顺序

左侧用于分类切换，右侧内容在同一标题下沿纵向排布。 画面包括导航（Spot）、列表（Trade）、入口（Download）。

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 导航 | Spot、Futures、Options、Data Granularity | 切换可见栏目 | 栏目入口与当前内容分区 |
| 列表 | Trade、Aggregated Trades、Book Ticker、Trading Volume、Index Price | 浏览对应记录或说明 | 同类条目沿同一列堆叠 |
| 入口 | Download | 访问可见功能 | 同组入口在一行排列 |

## 可复用细节

分类与设置内容中，Spot提供本页定位，Download位于对应内容区。栏目入口与当前内容分区。同类条目沿同一列堆叠。同组入口在一行排列。

## 待验证

截图仅支持可见布局。HTML 使用示例行情、身份字段、图表和不可扫描的码图占位。后续交易、保存和反馈行为待验证。
