# API 用量月份总览与分项费用

Mistral AI，web，截图 109。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/3782d48c-733c-43ef-8834-76dd55d62c90.webp)

## 用途与归类

查看本月用量和不同能力的计费。analytics → api-usage → period-summary-and-category-cost-rows。

## 布局顺序

主区上部 → 主体上部 → 主体下部

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 主区上部 | API usage for February、用量周期、显示选项 | 选择统计范围 | 月份在标题处 |
| 主体上部 | 总量、储存用量或当前开销 | 核对总览 | 小卡并排 |
| 主体下部 | Completion、Fine-tuning Training、Model Storage | 核对费用 | 分项分组纵排，金额靠右 |

## 可复用细节

费用类别以分段行展示，预览数据为占位。

## 待验证

截图之外的提交、测试及响应式行为待验证。
