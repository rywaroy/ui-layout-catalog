# Audit log

Front Web，web，截图 464。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/654d1f27-b218-43b3-a2e1-04f338319ecb.webp)

## 用途与归类

用日期和操作者核对审计记录。List → Audit → FilterableLogAndDefinitionRail。

## 布局顺序

标题 → 左·导航 → 中·筛选 → 中·表格 → 右·正文

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 左·导航 | Home / Security / Audit log | 切换同一模块的分区 | 当前分区在目录中标出 |
| 中·筛选 | Date range / Updated by / Updated resource / Event | 切换分类、日期或筛选条件 | 横向控件位于结果前方 |
| 中·表格 | Audit log,Date and time,Updated by,Updated resource,Event | 跨行查询与比较字段 | 表头与各数据列对齐 |
| 右·正文 | Audit log | 阅读说明或业务规则 | 文字随阅读顺序纵向展开 |

## 可复用细节

当前分区在目录中标出。横向控件位于结果前方。表头与各数据列对齐。文字随阅读顺序纵向展开。

## 待验证

HTML 为静态布局参考。图片、地图、图表与表格数据为示意，个人资料和付款字段留空。提交结果、滚动区边界及未显示内容待验证。
