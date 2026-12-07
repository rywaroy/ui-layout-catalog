# Account Statement

Binance Web，web，截图 699。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/14bfd68b-ea2c-48b4-8090-295a62c8b32a.webp)

## 用途与归类

按日期账号和币种查询对账单。仪表盘 → 对账单 → 条件搜索与余额分组。

## 布局顺序

左侧保持账户导航，主体按标题、余额或设置、明细的顺序展开。 画面包括筛选（Date）、指标（Total Value）、表格（Asset）。

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 筛选 | Date、Account、Wallet、Denomination | 缩小当前集合 | 控件出现在结果上方 |
| 指标 | Total Value、Spot、Funding、Cross Margin | 对比汇总数字 | 采用等高指标卡 |
| 表格 | Asset、Amount、Value | 扫描字段和记录 | 表头与数据列保持对应 |
| 按钮 | Search、Export | 可见入口 | 同一组操作沿共同边线排列 |

## 可复用细节

账户导航与主体内容中，Date提供本页定位，Search位于对应内容区。控件出现在结果上方。采用等高指标卡。表头与数据列保持对应。

## 待验证

截图仅支持可见布局。HTML 使用示例行情、身份字段、图表和不可扫描的码图占位。后续交易、保存和反馈行为待验证。
