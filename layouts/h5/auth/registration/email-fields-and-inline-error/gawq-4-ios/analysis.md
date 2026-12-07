# 邮箱注册表单与就地校验

Gawq，iOS App，截图 4。H5 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/f3163bb3-7b5e-4ffe-8ef6-87d337c5f16d.webp)

## 用途与归类

创建账户并修复邮箱格式错误。auth → registration → email-fields-and-inline-error。

## 布局顺序

上部 → 输入 → 底部

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 上部 | Sign up with Email、注册用途说明 | 定位创建流程 | 字段之前 |
| 输入 | Your name、Your email、Password、Confirm Password、Invalid email address | 录入凭据并校验 | 纵排，邮箱错误紧邻字段 |
| 底部 | Create an account | 提交开户 | 贴底 |

## 可复用细节

截图显示邮箱行校验反馈。

## 待验证

真实文章、评论提交、账户设置及推荐效果需实机确认。
