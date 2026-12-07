# 跨周期指标对照仪表盘

GitLab，web，截图 318。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/9c98625b-eba1-4749-9b64-5cdac2580d32.webp)

## 用途与归类

按月和最近汇总周期查看研发指标。dashboard → analytics → period-comparison。

## 布局顺序

页首 → 摘要 → 对照表

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 页首 | Value Streams Dashboard、Background aggregation not enabled | 说明适用范围及状态 | 位于项目摘要之前 |
| 摘要 | Project、Users、Issues、Merge requests、Pipelines | 浏览范围计数 | 位于指标矩阵上方 |
| 对照表 | Metric、July、August、Month to date、Past 6 months | 逐行比较并查看历史趋势 | 横跨内容区 |

## 可复用细节

以上区块可作为布局骨架，操作入口按各区块所列顺序布置。

## 待验证

仅依据截图记录可见状态，后续交互与响应式行为待验证。
