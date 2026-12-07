# Test Identity Provider

WorkOS Web，web，截图 187。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/e8b29305-4b18-4bcf-9b7a-a0d5895da0ac.webp)

## 用途与归类

填写测试用户属性并模拟身份验证。表单 → 测试身份提供方 → 双模式模拟输入。

## 布局顺序

居中窄内容区 → 标签 → 字段 → 操作

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 标签 | Return as SSO profile / Return an error | 页面信息或操作 | 同层入口或状态在一行排列 |
| 字段 | Email / First name / Last name / Groups | 页面信息或操作 | 字段按填写顺序纵排 |
| 操作 | Continue · Reset | 页面信息或操作 | 主操作单独分组 |

## 可复用细节

同层入口或状态在一行排列。字段按填写顺序纵排。主操作单独分组。

## 待验证

账户资料、组织标识、密钥及事件数据用示例替代。页面以静态结构表现，接入和数据变更行为待验证。
