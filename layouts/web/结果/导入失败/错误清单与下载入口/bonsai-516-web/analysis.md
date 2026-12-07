# Import Data — Errors

Bonsai Web，web，截图 516。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/9f9be7d2-1259-4f18-b953-9eb51a1748e8.webp)

## 用途与归类

检查逐行导入错误并定位数据下载。结果 → 导入失败 → 错误清单与下载入口。

## 布局顺序

全局导航在左，业务标题及操作在右，当前任务模块沿正文依次展开。 可见区包括表单（Data type）、列表（Row-level mapping errors）、摘要（Download Data as CSV）。

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 表单 | Data type | 按字段标签逐项输入 | 标签在上，控件沿同一列对齐 |
| 列表 | Row-level mapping errors、Missing required amounts、Invalid dates | 浏览对应记录或说明 | 同类条目沿同一列堆叠 |
| 摘要 | Download Data as CSV | 阅读状态或说明 | 独立容器划开摘要与操作 |

## 可复用细节

标签在上，控件沿同一列对齐。同类条目沿同一列堆叠。独立容器划开摘要与操作。

## 待验证

仅覆盖来源截图的可见范围。客户、账单、金额、预览样张和图形使用示例或占位。发送、保存或付款等操作需在实际服务验证。
