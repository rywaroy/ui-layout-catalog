# Authentication

WorkOS Web，web，截图 109。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/fe7dba3a-f1c1-4922-bed4-f4e80517a11c.webp)

## 用途与归类

配置托管登录及外部认证提供方。设置 → 认证方式管理 → 带状态的提供方卡片。

## 布局顺序

左侧应用导航与纵向内容区 → 集成 → 操作

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 集成 | AuthKit · Enabled / Single Sign-On · Enabled / Google OAuth · Enabled / Microsoft OAuth · Enabled / Stripe entitlements | 页面信息或操作 | 提供方和启用状态在纵列呈现 |
| 操作 | Customize AuthKit · Configure | 页面信息或操作 | 主操作单独分组 |

## 可复用细节

提供方和启用状态在纵列呈现。主操作单独分组。

## 待验证

账户资料、组织标识、密钥及事件数据用示例替代。页面以静态结构表现，接入和数据变更行为待验证。
