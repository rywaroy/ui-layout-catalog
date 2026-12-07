# 微调模型表格与任务入口

Mistral AI，web，截图 6。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/751240d3-b3d8-4799-b406-b23e1275add9.webp)

## 用途与归类

查看微调模型、状态及关联任务。management → fine-tuned-models → filterable-status-table-and-job-link。

## 布局顺序

左侧 → 主区上部 → 主体

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 左侧 | 模型导航及控制台模块 | 定位当前管理区 | 独立侧栏 |
| 主区上部 | Fine-tuned models、过滤、Fine-tune a model、Jobs | 搜索与启动任务 | 工具行放在结果表之前 |
| 主体 | Name、Base model、Creation date、Job ID、状态 | 比较并进入模型 | 列表列对齐，徽标靠字段 |

## 可复用细节

91、94 为微调模型记录数量和状态变化。

## 待验证

截图之外的提交、测试及响应式行为待验证。
