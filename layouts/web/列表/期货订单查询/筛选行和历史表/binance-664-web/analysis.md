# Transaction History

Binance Web，web，截图 664。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/4ff44260-8db6-4f44-97e9-3eb9d9876406.webp)

## 用途与归类

按类别和日期查询期货记录。列表 → 期货订单查询 → 筛选行和历史表。

## 布局顺序

左侧保持账户导航，主体按标题、余额或设置、明细的顺序展开。 画面包括导航（Open Orders）、筛选（Time Range）、表格（Date）。

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 导航 | Open Orders、Order History、Trade History、Transaction History、Funding Fee | 切换可见栏目 | 栏目入口与当前内容分区 |
| 筛选 | Time Range、Type、Asset | 缩小当前集合 | 控件出现在结果上方 |
| 表格 | Date、Asset、Type、Amount | 扫描字段和记录 | 表头与数据列保持对应 |
| 按钮 | Search、Reset | 可见入口 | 同一组操作沿共同边线排列 |

## 可复用细节

账户导航与主体内容中，Open Orders提供本页定位，Search位于对应内容区。栏目入口与当前内容分区。控件出现在结果上方。表头与数据列保持对应。

## 待验证

截图仅支持可见布局。HTML 使用示例行情、身份字段、图表和不可扫描的码图占位。后续交易、保存和反馈行为待验证。
