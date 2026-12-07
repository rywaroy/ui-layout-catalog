# Edit User

Clerk Web，web，截图 38。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/8743c295-232c-448c-a763-3657f01af0e6.webp)

## 用途与归类

修改姓名、组织权限和不同种类的元数据。设置 → 认证用户编辑 → 个人字段、权限和元数据。

## 布局顺序

左导航与右侧主区 → 标题 → 字段 → 开关 → 卡片 → 操作

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 字段 | First name / Last name | 可见内容或操作 | 字段按填写顺序纵排 |
| 开关 | Allow user to create organizations / Allow user to delete their account | 可见内容或操作 | 每项通知在右侧有独立控件 |
| 卡片 | Metadata · Public · Private · Unsafe | 可见内容或操作 | 纵排卡片各自拥有边界 |
| 操作 | Reset changes · Save changes | 可见内容或操作 | 主操作单独分组 |

## 可复用细节

字段按填写顺序纵排。每项通知在右侧有独立控件。纵排卡片各自拥有边界。主操作单独分组。

## 待验证

邮箱、组织信息、事件载荷及密钥均使用示例或遮蔽。认证、授权、账单及事件投递待验证。
