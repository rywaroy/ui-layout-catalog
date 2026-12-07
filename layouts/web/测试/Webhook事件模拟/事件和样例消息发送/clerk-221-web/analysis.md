# Webhook Testing

Clerk Web，web，截图 221。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/19a77945-af0a-406b-b9a3-82de26b99307.webp)

## 用途与归类

选择样例事件并发送测试消息。测试 → Webhook事件模拟 → 事件和样例消息发送。

## 布局顺序

左导航与右侧主区，主区与辅助内容分列 → 标题 → 标签 → 提示 → 字段 → 卡片 → 操作 → 侧栏

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 标签 | Overview / Advanced / Testing | 可见内容或操作 | 同层入口或状态在一行排列 |
| 提示 | Generate a sample message for integration tests | 可见内容或操作 | 辅助说明靠近入口 |
| 字段 | Event type | 可见内容或操作 | 字段按填写顺序纵排 |
| 卡片 | Message schema overview | 可见内容或操作 | 纵排卡片各自拥有边界 |
| 操作 | Send example | 可见内容或操作 | 主操作单独分组 |
| 侧栏 | Endpoint · Event subscriptions · Signing secret masked | 可见内容或操作 | 与主工作区并排放置 |

## 可复用细节

同层入口或状态在一行排列。辅助说明靠近入口。字段按填写顺序纵排。纵排卡片各自拥有边界。主操作单独分组。与主工作区并排放置。

## 待验证

邮箱、组织信息、事件载荷及密钥均使用示例或遮蔽。认证、授权、账单及事件投递待验证。
