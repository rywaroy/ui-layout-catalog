# 审计日志时间分布与事件表格

Grok，web，截图 149。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/95be4a88-d84c-4bba-9879-45357425ab9b.webp)

## 用途与归类

按时间检索操作，并核对事件和操作者。audit → activity → date-range-chart-and-event-table。

## 布局顺序

顶部 → 数据区

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 顶部 | Audit Log、日期范围 | 选择查看时间 | 标题与范围分列 |
| 数据区 | 趋势图、Search、Event ID、Event Time、Description、User | 过滤并对照事件 | 图先于筛选和表格 |

## 可复用细节

时间范围入口靠右，趋势及明细共享内容宽度。189 和 191 展开日期浮层。

## 待验证

截图之外的提交、流式更新与响应式行为待验证。
