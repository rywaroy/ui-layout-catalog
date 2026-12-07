# 数据库状态、规格及连接属性

Render，web，截图 53。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/a71f3bbe-e9af-4ff9-ac3b-3873da878f8c.webp)

## 用途与归类

查看数据库状态、实例规格和连接入口。database → overview → status-details-instance-and-connection-properties。

## 布局顺序

上方 → 主体 → 下部

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 上方 | 实例名称、计划、状态通知、Connect | 确认资源身份 | 主要动作在头部右侧 |
| 主体 | Info、General、状态、版本、区域 | 核对资源元数据 | 常规属性分组 |
| 下部 | Postgres Instance、High Availability、Connections | 核对规格和连接信息 | 每组独立卡，连接字段集中 |

## 可复用细节

54 滚到实例与连接属性；59 是状态变化。

## 待验证

配置提交、构建状态、权限和计费需在产品中核实。
