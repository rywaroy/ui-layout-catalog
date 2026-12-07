# Create Webhook Endpoint

Clerk Web，web，截图 212。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/abb17fb9-639c-4216-83dd-a76558b33ded.webp)

## 用途与归类

填写目标地址并选取需要接收的事件。表单 → 创建Webhook端点 → 地址和事件勾选。

## 布局顺序

左导航与右侧主区 → 标题 → 字段 → 多选 → 卡片 → 操作

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 字段 | Endpoint URL / Description | 可见内容或操作 | 字段按填写顺序纵排 |
| 多选 | Example user created event / Example user updated event / Example session event | 可见内容或操作 | 事件名称和勾选状态同排 |
| 卡片 | Advanced Configuration | 可见内容或操作 | 纵排卡片各自拥有边界 |
| 操作 | Create · Cancel | 可见内容或操作 | 主操作单独分组 |

## 可复用细节

字段按填写顺序纵排。事件名称和勾选状态同排。纵排卡片各自拥有边界。主操作单独分组。

## 待验证

邮箱、组织信息、事件载荷及密钥均使用示例或遮蔽。认证、授权、账单及事件投递待验证。截图中展开的局部编辑或事件选择菜单只用于辨认字段，示意页呈现基础布局。
