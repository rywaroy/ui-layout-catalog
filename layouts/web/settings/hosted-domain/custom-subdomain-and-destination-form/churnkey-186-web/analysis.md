# 托管子域名与完成后重定向

Churnkey，web，截图 186。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/a25b638d-a235-4c8c-9d1f-d1c2d2b6256a.webp)

## 用途与归类

管理客户页面的域名和完成后的目标地址。settings → hosted-domain → custom-subdomain-and-destination-form。

## 布局顺序

域名 → 跳转

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 域名 | Custom Subdomain、Verified、Primary、Verify、Delete、Begin Subdomain Verification | 添加或验证托管域 | 管理行在输入之前 |
| 跳转 | Flow Completion Redirects、Redirect URL、Subdomain Fallback | 配置跳转与备用地址 | 分为独立面板 |

## 可复用细节

域名、状态和地址均采用示例数据。

## 待验证

截图可确认结构，权限、发送、发布和数据统计行为待验证。
