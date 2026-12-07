# Worker Metrics

Cloudflare Web，web，截图 204。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/969bbce4-961f-4c8e-9d10-321733e727e6.webp)

## 用途与归类

比较部署期间的请求和分布。报告 → Worker流量 → 版本表、请求与地域分布。

## 布局顺序

左侧导航 → 工作区 → 标题 → 标签 → 表格 → 图表 → 地图

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 标签 | Deployments / Metrics / Logs / Triggers / Settings | 可见信息或入口 | 同层入口或状态在一行排列 |
| 表格 | Version,Deployed,Requests,Errors / Example version,Today,123,0 | 可见信息或入口 | 数据按统一列轴对齐 |
| 图表 | Requests | 可见信息或入口 | 可视化置于独立卡片内，先读标题再读图 |
| 地图 | Request Distribution | 可见信息或入口 | 用较大地图表现地理分布，指标与地图相邻 |

## 可复用细节

同层入口或状态在一行排列。数据按统一列轴对齐。可视化置于独立卡片内，先读标题再读图。用较大地图表现地理分布，指标与地图相邻。

## 待验证

重新绘制配色与图形，域名、邮箱、网络指标、认证码和部署信息使用示例或占位。筛选联动、规则发布、订阅和认证待验证。
