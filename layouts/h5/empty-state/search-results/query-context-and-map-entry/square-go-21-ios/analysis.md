# 搜索无结果：查询条件、说明和地图入口

Square Go，iOS App，截图 21。H5 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/642b8fd9-423e-40f7-8f7f-141bbd589ccf.webp)

## 用途与归类

确认找不到服务结果并切换地图检查范围。empty-state → search-results → query-context-and-map-entry。

## 布局顺序

搜索题头 → 空态 → 底部

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 搜索题头 | Haircut · Nearby、返回 | 核对当前查询 | 小题栏保持可见 |
| 空态 | No results found、解释 | 确认未匹配 | 短提示居中 |
| 底部 | Map View、应用导航 | 更换浏览方式 | 地图按钮独立于标签导航 |

## 可复用细节

搜索标签保留关键词与 Nearby，内容区只显示精简空态。

## 待验证

截图之外的实时可用性、预订、通知和提交行为待验证。
