# Password Reset

beehiiv Web，web，截图 386。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/266ccae5-b17f-48fc-bb3d-15447b207ec2.webp)

## 用途与归类

变更密码并进入双重验证设置。设置 → 账号安全 → 密码与双重验证分段。

## 布局顺序

左侧用于分类切换，右侧内容在同一标题下沿纵向排布。 主要区块为导航（Account）、表单（Current Password）、摘要（Two-Factor Authentication）。

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 导航 | Account、Profile、Password、Notifications | 切换可见栏目 | 栏目入口与当前内容分区 |
| 表单 | Current Password、New Password、Confirm Password | 按字段标签逐项输入 | 标签在上，控件沿同一列对齐 |
| 摘要 | Two-Factor Authentication | 阅读状态或说明 | 独立容器划开摘要与操作 |
| 按钮 | Reset Password、Set Up | 可见入口 | 同一组操作沿共同边线排列 |

## 可复用细节

分类与设置内容的区块关系见上表。页面优先呈现Account，随后可定位到Reset Password。

## 待验证

截图范围之外的导航、保存反馈及窄屏行为待验证。HTML 中的指标和媒体使用占位。
