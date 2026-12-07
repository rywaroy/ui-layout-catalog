# Webhook Endpoint Overview

Clerk Web，web，截图 217。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/4350cba4-21b3-4b57-a255-60cb399dbfcb.webp)

## 用途与归类

核对投递摘要和端点设置。详情 → Webhook端点监控 → 标签消息列表与端点属性。

## 布局顺序

左导航与右侧主区，主区与辅助内容分列 → 标题 → 标签 → 标签 → 卡片 → 表格 → 侧栏

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 标签 | Endpoints / Event Catalog / Logs / Activity | 可见内容或操作 | 同层入口或状态在一行排列 |
| 标签 | Overview / Advanced / Testing | 可见内容或操作 | 同层入口或状态在一行排列 |
| 卡片 | Description / Attempts delivery status | 可见内容或操作 | 纵排卡片各自拥有边界 |
| 表格 | Message,Delivery status,Timestamp / Example event,Succeeded,Example time | 可见内容或操作 | 数据按统一列轴对齐 |
| 侧栏 | Created date · Subscribed events · Signing secret masked | 可见内容或操作 | 与主工作区并排放置 |

## 可复用细节

同层入口或状态在一行排列。纵排卡片各自拥有边界。数据按统一列轴对齐。与主工作区并排放置。

## 待验证

邮箱、组织信息、事件载荷及密钥均使用示例或遮蔽。认证、授权、账单及事件投递待验证。
