# Worker Performance

Cloudflare Web，web，截图 205。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/3eaf8d03-c390-42b4-b422-bff0cfddaa5c.webp)

## 用途与归类

监视 CPU、墙钟时间和上下文指标。报告 → Worker资源 → 四宫格性能指标图。

## 布局顺序

左侧导航 → 工作区 → 标题 → 标签 → 图表

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 标签 | Deployments / Metrics / Logs / Triggers / Settings | 可见信息或入口 | 同层入口或状态在一行排列 |
| 图表 | CPU Time / Wall Time / Execution duration / Request duration | 可见信息或入口 | 可视化置于独立卡片内，先读标题再读图 |

## 可复用细节

同层入口或状态在一行排列。可视化置于独立卡片内，先读标题再读图。

## 待验证

重新绘制配色与图形，域名、邮箱、网络指标、认证码和部署信息使用示例或占位。筛选联动、规则发布、订阅和认证待验证。
