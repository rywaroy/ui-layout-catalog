# 微调任务结果与参数、训练文件

Mistral AI，web，截图 85。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/bf1a12ae-cad5-4ae5-9baf-7f75e0855b3c.webp)

## 用途与归类

追查某次训练状态和配置信息。detail → model-training → job-status-metadata-and-file-table。

## 布局顺序

上部 → 主体 → 下部

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 上部 | 任务 ID、状态通知 | 确认任务对象 | 状态提示在详细字段之前 |
| 主体 | Model、Status、Cost、Training time、Training tokens、参数 | 核对运行配置 | 左标签右值的分段行 |
| 下部 | Training files、结果表 | 查看训练记录 | 文件条目置于参数下 |

## 可复用细节

任务详情与任务列表的用途分别为排查和导航。

## 待验证

截图之外的提交、测试及响应式行为待验证。
