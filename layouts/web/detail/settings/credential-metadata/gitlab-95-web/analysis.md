# 凭据详情与指纹信息

GitLab，web，截图 95。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/d637f277-bbe2-4ef7-a5da-4ff72c03eabb.webp)

## 用途与归类

查看凭据用途、有效期和指纹摘要。detail → settings → credential-metadata。

## 布局顺序

设置侧栏 → 页首 → 详情

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 设置侧栏 | User settings、SSH Keys | 切换账户设置 | 主区左侧 |
| 页首 | SSH Key、Delete | 识别凭据并显示删除入口 | 位于详情之上 |
| 详情 | Usage type、Created、Last used、Expires、SSH Key、Fingerprints | 查看元数据、公钥和指纹 | 分别成组 |

## 可复用细节

以上区块可作为布局骨架，操作入口按各区块所列顺序布置。

## 待验证

仅依据截图记录可见状态，后续交互与响应式行为待验证。
