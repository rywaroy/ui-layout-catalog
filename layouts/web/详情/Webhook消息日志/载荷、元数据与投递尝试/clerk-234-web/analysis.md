# Webhook Message Details

Clerk Web，web，截图 234。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/4465346c-080f-4645-aca6-7979a515b422.webp)

## 用途与归类

查看一条事件的消息载荷和已记录投递尝试。详情 → Webhook消息日志 → 载荷、元数据与投递尝试。

## 布局顺序

左导航与右侧主区，主区与辅助内容分列 → 标题 → 标签 → 代码 → 表格 → 侧栏

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 标签 | Endpoints / Event Catalog / Logs / Activity | 可见内容或操作 | 同层入口或状态在一行排列 |
| 代码 | Example event payload with placeholder values | 可见内容或操作 | 等宽内容区支持长代码横向阅读 |
| 表格 | Attempt,Status,Timestamp / Example delivery,Succeeded,Example time | 可见内容或操作 | 数据按统一列轴对齐 |
| 侧栏 | Message ID · Event type · Created at | 可见内容或操作 | 与主工作区并排放置 |

## 可复用细节

同层入口或状态在一行排列。等宽内容区支持长代码横向阅读。数据按统一列轴对齐。与主工作区并排放置。

## 待验证

邮箱、组织信息、事件载荷及密钥均使用示例或遮蔽。认证、授权、账单及事件投递待验证。
