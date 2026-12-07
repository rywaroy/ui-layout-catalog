# Worker Deployments

Cloudflare Web，web，截图 209。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/7c53a7f0-4ad9-4b43-aeda-b27e40e67f4b.webp)

## 用途与归类

查看活跃版本、摘要指标及请求卡。概览 → Worker部署 → 统计卡、版本和监控图。

## 布局顺序

左侧导航 → 工作区 → 标题 → 标签 → 双列 → 表格 → 图表

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 标签 | Deployments / Metrics / Logs / Triggers / Settings | 可见信息或入口 | 同层入口或状态在一行排列 |
| 双列 | Requests / Errors / CPU time / Recent deployment | 可见信息或入口 | 主辅区域共享顶端对齐线 |
| 表格 | Version,Deployed,Requests,Errors / Example version,Today,0,0 | 可见信息或入口 | 数据按统一列轴对齐 |
| 图表 | Requests / Request Distribution | 可见信息或入口 | 可视化置于独立卡片内，先读标题再读图 |

## 可复用细节

同层入口或状态在一行排列。主辅区域共享顶端对齐线。数据按统一列轴对齐。可视化置于独立卡片内，先读标题再读图。

## 待验证

重新绘制配色与图形，域名、邮箱、网络指标、认证码和部署信息使用示例或占位。筛选联动、规则发布、订阅和认证待验证。
