# 监控详情健康时长、检查与响应图

Better Stack，web，截图 266。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/23103922-4a29-47aa-a66d-992daf299611.webp)

## 用途与归类

检查单个监控目标的运行和响应情况。detail → monitor → health-uptime-metrics-and-response-chart。

## 布局顺序

顶部 → 指标 → 图表

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 顶部 | 目标主机名、状态标记、Incidents、Configure 等入口 | 定位服务 | 标题动作区 |
| 指标 | Currently up for、Last check、Incidents | 核对可用性 | 并列指标卡 |
| 图表 | Response times、区域及 Day、Week、Month | 分析响应趋势 | 图表和时间标签 |

## 可复用细节

详情按目标显示状态和趋势。

## 待验证

真实告警、运行数据、保存、集成和付款结果需实机确认。
