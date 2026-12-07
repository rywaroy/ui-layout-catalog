# 自定义域名与 DNS 校验

Dub，web，截图 104。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/68aae585-dc7f-4125-a481-0fa8fb98c8dd.webp)

## 用途与归类

验证域名记录并管理默认域名。settings → domains → status-list-with-inline-dns-records。

## 布局顺序

工具栏 → 域名卡 → 默认域名

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 工具栏 | Search、Active、Archived、Add domain | 按状态管理域名 | 页首右侧 |
| 域名卡 | Primary、Invalid、A Record、CNAME Record、Type、Name、Value、TTL | 检查状态和配置记录 | 状态行下方展开记录表 |
| 默认域名 | Default Domains、品牌域名、开关 | 管理预设域名 | 纵列开关行 |

## 可复用细节

98 为同页空态，105 滚动到 Default Domains。

## 待验证

截图可确认页面结构，提交、校验和权限行为有待验证。
