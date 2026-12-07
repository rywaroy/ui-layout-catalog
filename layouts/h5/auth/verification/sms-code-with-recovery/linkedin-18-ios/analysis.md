# 手机验证码与重发渠道

LinkedIn，iOS App，截图 18。H5 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/7f6f16ad-2319-46ac-8b8c-657e91e48561.webp)

## 用途与归类

录入手机验证码并可通过短信或电话重发。auth → verification → sms-code-with-recovery。

## 布局顺序

顶部 → 说明输入 → 恢复与提交

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 顶部 | 产品标识、Cancel | 退出验证 | 独立顶栏 |
| 说明输入 | Enter the code that was sent…、验证码输入 | 录入手机收到的码 | 说明后接输入 |
| 恢复与提交 | Resend code by SMS、Resend code by phone call、Submit | 重发或提交 | 恢复入口纵排在主按钮之前 |

## 可复用细节

多个重发渠道集中在验证码与提交之间。

## 待验证

基于截图记录可见结构，真实提交与后续流程待验证。
