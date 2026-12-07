# Sessions

Clerk Web，web，截图 144。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/5eb0e700-307b-49ba-943d-209884a1036d.webp)

## 用途与归类

管理会话期限及自定义会话声明。设置 → 会话生命周期 → 分组规则、期限字段和开关。

## 布局顺序

左导航与右侧主区 → 标题 → 卡片 → 开关 → 字段 → 卡片

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 卡片 | Session lifetime | 可见内容或操作 | 纵排卡片各自拥有边界 |
| 开关 | Maximum lifetime / Inactivity timeout | 可见内容或操作 | 每项通知在右侧有独立控件 |
| 字段 | Maximum session duration | 可见内容或操作 | 字段按填写顺序纵排 |
| 卡片 | Customize session token / Multi-session handling | 可见内容或操作 | 纵排卡片各自拥有边界 |

## 可复用细节

纵排卡片各自拥有边界。每项通知在右侧有独立控件。字段按填写顺序纵排。

## 待验证

邮箱、组织信息、事件载荷及密钥均使用示例或遮蔽。认证、授权、账单及事件投递待验证。
