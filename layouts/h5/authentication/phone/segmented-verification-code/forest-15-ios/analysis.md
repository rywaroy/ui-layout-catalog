# 短信验证码独立输入格

Forest，iOS App，截图 15。H5 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/94792870-93d0-4e98-aa5b-27385c5efb65.webp)

## 用途与归类

填写验证码或等待重新发送。authentication → phone → segmented-verification-code。

## 布局顺序

顶部 → 主体 → 下方

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 顶部 | 返回、Phone Verification、进度条 | 辨识步骤 | 保留原流程头部 |
| 主体 | Enter the code、目标手机号、Verification code | 录入短信码 | 六格同行 |
| 下方 | Resend code in 28s、Next | 重发或继续 | 重发计时靠近输入格 |

## 可复用细节

重发倒计时出现在输入下方。

## 待验证

截图之外的提交和滚动行为待验证。
