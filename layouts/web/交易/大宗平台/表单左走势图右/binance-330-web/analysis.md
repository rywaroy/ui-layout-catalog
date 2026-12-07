# OTC Trading

Binance Web，web，截图 330。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/dae355ce-dbd6-4d79-86a7-c35f6c245cd1.webp)

## 用途与归类

查看报价趋势并录入大宗交易参数。交易 → 大宗平台 → 表单左走势图右。

## 布局顺序

左侧和右侧并排，按当前任务分别承载资料、表单或产品示意。 画面包括表单（Buy or Sell）、折线（BTC/USDT Price）、列表（Recent Trades）。

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 表单 | Buy or Sell、Price、Amount | 按字段标签逐项输入 | 标签在上，控件沿同一列对齐 |
| 折线 | BTC/USDT Price | 查看时序变化 | 时间轴与数值绘图区分开 |
| 列表 | Recent Trades | 浏览对应记录或说明 | 同类条目沿同一列堆叠 |
| 按钮 | Place Order | 可见入口 | 同一组操作沿共同边线排列 |

## 可复用细节

两列结构中，Buy or Sell提供本页定位，Place Order位于对应内容区。标签在上，控件沿同一列对齐。时间轴与数值绘图区分开。同类条目沿同一列堆叠。

## 待验证

截图仅支持可见布局。HTML 使用示例行情、身份字段、图表和不可扫描的码图占位。后续交易、保存和反馈行为待验证。
