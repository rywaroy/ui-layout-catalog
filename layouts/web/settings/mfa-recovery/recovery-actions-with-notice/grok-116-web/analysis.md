# 认证恢复密钥管理

Grok，web，截图 116。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/a62c595b-4b35-4758-95f2-ca02456671fb.webp)

## 用途与归类

查找或生成多因素认证恢复密钥。settings → mfa-recovery → recovery-actions-with-notice。

## 布局顺序

左侧 → 主体

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 左侧 | Security、Sessions | 在账号设置中定位 | 左导航仍显示 |
| 主体 | Manage recovery keys、Generate | 读取说明并生成密钥 | 按组标题与操作横向分离 |

## 可复用细节

不同于二维码绑定，主区是一组短说明和右侧生成操作，下面留白。

## 待验证

截图之外的提交、流式更新与响应式行为待验证。
