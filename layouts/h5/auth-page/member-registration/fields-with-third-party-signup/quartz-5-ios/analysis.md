# 会员帐号注册

Quartz，iOS App，截图 5。H5 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/b5e0d8f5-9ab5-438a-bbe3-7200ed5774b2.webp)

## 用途与归类

填写注册信息或选择第三方登录。auth-page → member-registration → fields-with-third-party-signup。

## 布局顺序

注册说明 → 字段 → 下一步 → 第三方入口 → 已有账号入口

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 表单 | 名字、Email、Password | 输入账号资料 | 说明之后纵向排列 |
| 主操作 | Next | 继续注册 | 截图为空表单状态 |
| 替代入口 | Continue with Apple、Log in | 使用第三方注册或现有账号 | 紧接表单 |

## 可复用细节

注册页将首个步骤限制在账号创建所需信息。

## 待验证

入口触发后的行为需要交互验证。
