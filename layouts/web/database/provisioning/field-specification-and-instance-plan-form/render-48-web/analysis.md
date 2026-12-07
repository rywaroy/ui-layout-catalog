# 数据库规格表单与实例方案选择

Render，web，截图 48。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/8fbb9a34-216c-4285-9bb8-dfa42d62ee2d.webp)

## 用途与归类

设置实例名称、区域和版本，并选择资源方案。database → provisioning → field-specification-and-instance-plan-form。

## 布局顺序

标题下 → 下部 → 底部

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 标题下 | New Postgres、Name、Project、Database、User、Region、Version | 配置基本和部署属性 | 标签说明列与输入列对照 |
| 下部 | Plan Options、Instance Type、Storage、High Availability | 选择数据库资源及附加配置 | 方案逐区展开 |
| 底部 | 创建动作 | 提交实例配置 | 紧随审核区域 |

## 可复用细节

49 为基本信息已填，50、51 滚到方案区。

## 待验证

配置提交、构建状态、权限和计费需在产品中核实。
