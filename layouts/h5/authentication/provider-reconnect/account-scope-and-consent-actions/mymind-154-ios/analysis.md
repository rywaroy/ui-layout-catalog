# 第三方登录重连与确认

mymind，iPhone 上访问的移动网页，截图 154。H5 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/60a74b5b-df07-4f0e-83cc-8e01ac92185f.webp)

## 用途与归类

确认用于重新登录的账号及相关政策。authentication → provider-reconnect → account-scope-and-consent-actions。

## 布局顺序

身份 → 同意

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 身份 | You’re signing back in、账户选择入口 | 确认账号 | 提示和身份值连续 |
| 同意 | Privacy Policy、Terms of Service、Cancel、Continue | 决定是否继续重连 | 说明在双按钮前 |

## 可复用细节

账号和政策提前于两个确认按钮。

## 待验证

截图可确认可见结构，保存、系统授权及服务端结果待验证。
