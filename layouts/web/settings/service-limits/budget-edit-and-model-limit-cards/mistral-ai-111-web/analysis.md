# 月度限额与模型速率限额

Mistral AI，web，截图 111。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/bc84be83-3012-4e31-925d-028f8816063f.webp)

## 用途与归类

更新花费限制并核对服务允许用量。settings → service-limits → budget-edit-and-model-limit-cards。

## 布局顺序

左侧 → 主体上部 → 下部

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 左侧 | Limits 及设置项 | 定位限制设置 | 共用侧栏 |
| 主体上部 | Completion monthly limit、Usage limit、Update limit、当前使用 | 管理预算 | 左说明右字段 |
| 下部 | Completion rate limiting、Requests per second、模型限额、Fine-tuning limits | 比较限额 | 按模型和能力分组 |

## 可复用细节

112 为更新反馈，125、126 下滚至模型及微调限制。

## 待验证

截图之外的提交、测试及响应式行为待验证。
