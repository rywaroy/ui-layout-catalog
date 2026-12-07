# Email Routing Overview

Cloudflare Web，web，截图 70。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/830e8334-a9bb-431c-9d9c-8c7544429fb0.webp)

## 用途与归类

对照处理量并过滤转发事件。概览 → 邮件活动 → 统计图和活动日志。

## 布局顺序

左侧导航 → 工作区 → 标题 → 图表 → 字段 → 表格

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 图表 | Total received · Forwarded · Dropped | 可见信息或入口 | 可视化置于独立卡片内，先读标题再读图 |
| 字段 | Sender / Custom address / Result / Source email | 可见信息或入口 | 字段按填写顺序纵排 |
| 表格 | Sender,Custom address,Arrival,Result / sender@example.org,mail@example.org,Today,Forwarded | 可见信息或入口 | 数据按统一列轴对齐 |

## 可复用细节

可视化置于独立卡片内，先读标题再读图。字段按填写顺序纵排。数据按统一列轴对齐。

## 待验证

重新绘制配色与图形，域名、邮箱、网络指标、认证码和部署信息使用示例或占位。筛选联动、规则发布、订阅和认证待验证。
