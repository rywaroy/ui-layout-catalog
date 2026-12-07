# User Details

Snowflake，web，截图 30。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/67e0a875-51c4-42d1-8f21-64c5acc4d8c5.webp)

## 用途与归类

查看数据库用户的身份信息、权限及授权角色。account-page → database-user-role-and-grants。

## 布局顺序

身份 → 授权

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 身份 | Login name、Default role、Warehouse、Enabled | 核对账号 | 多列信息卡 |
| 授权 | Privileges、Granted Roles、Grant Role | 查看访问范围 | 下方分区与授权表 |

## 可复用细节

身份属性可多列展示；权限和角色授权单独成组以便查阅。

## 待验证

截图支持可见结构。权限、运行状态、计费和跳转行为待验证。
