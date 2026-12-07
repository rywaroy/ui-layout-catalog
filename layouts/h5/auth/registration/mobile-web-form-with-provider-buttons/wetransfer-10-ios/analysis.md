# 移动网页注册表单和第三方方式

WeTransfer，iOS App，截图 10。H5 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/c6d4a4e2-2f81-4b97-8984-088b6c40d331.webp)

## 用途与归类

通过合作服务或邮箱创建账号。auth → registration → mobile-web-form-with-provider-buttons。

## 布局顺序

上方 → 主体 → 底部

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 上方 | 第三方按钮、Or better yet | 选注册方式 | 宽按钮逐行排列 |
| 主体 | Email、First Name、Surname、Password | 填写凭据 | 单列字段 |
| 底部 | 条款与 Create account | 接受条款后提交 | 说明紧接主要操作 |

## 可复用细节

113 为同一认证门户切换登录，去除姓名字段并添加找回密码入口。

## 待验证

上传下载、权限、时间限制与认证结果需在产品中验证。
