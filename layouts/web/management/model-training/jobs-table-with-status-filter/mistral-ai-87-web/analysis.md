# 微调任务状态列表

Mistral AI，web，截图 87。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/061cfc1c-8e6d-47c4-a1c8-6a30e1773ad2.webp)

## 用途与归类

按状态查找最近的微调任务。management → model-training → jobs-table-with-status-filter。

## 布局顺序

左侧 → 主区上部 → 主体

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 左侧 | 控制台导航 | 回到模型目录 | 保持通用侧栏 |
| 主区上部 | Fine-tuning jobs、搜索、Filters | 定位任务 | 紧凑工具区 |
| 主体 | Status、Job、Base model、Created、Actions | 比较状态并打开记录 | 列标题与条目对齐 |

## 可复用细节

任务状态是首列，与微调模型的名称首列有区分。

## 待验证

截图之外的提交、测试及响应式行为待验证。
