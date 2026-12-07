# Audit Logs

WorkOS Web，web，截图 141。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/2eb39b1d-de1f-4311-98dd-6969188d34e4.webp)

## 用途与归类

检查审计事件模式及版本。列表 → 审计日志事件模式 → 配置状态和事件表。

## 布局顺序

左侧应用导航与纵向内容区 → 提示 → 搜索 → 操作 → 表格

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 提示 | Audit Logs configuration applies to all environments in this workspace | 页面信息或操作 | 辅助说明靠近入口 |
| 搜索 | Filter events by action | 页面信息或操作 | 搜索或问题输入在结果之前 |
| 操作 | Create an event | 页面信息或操作 | 主操作单独分组 |
| 表格 | Action,Target types,Current version / employee.profile_updated,employee,1 | 页面信息或操作 | 数据按统一列轴对齐 |

## 可复用细节

辅助说明靠近入口。搜索或问题输入在结果之前。主操作单独分组。数据按统一列轴对齐。

## 待验证

账户资料、组织标识、密钥及事件数据用示例替代。页面以静态结构表现，接入和数据变更行为待验证。
