# 指标图表栈与事件时间线侧栏

Render，web，截图 65。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/77badab8-b9ba-4af2-afad-6b0db44a4eb7.webp)

## 用途与归类

核对资源指标变化和同期事件。observability → metrics → chart-stack-and-pinned-event-timeline。

## 布局顺序

左侧 → 主区上方 → 主体

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 左侧 | 资源详情目录、Metrics | 进入监控 | 沿用资源侧栏 |
| 主区上方 | 指标筛选、时间范围、间隔 | 调整采样视图 | 工具栏位于各图之前 |
| 主体 | 内存、CPU 或网络图表、Event timeline | 并读指标与事件 | 左侧图表纵向排列，右侧保持事件列表 |

## 可复用细节

45、46 的 Web 服务网络监控和 66 的数据库下滚视图均采用这组布局。

## 待验证

配置提交、构建状态、权限和计费需在产品中核实。
