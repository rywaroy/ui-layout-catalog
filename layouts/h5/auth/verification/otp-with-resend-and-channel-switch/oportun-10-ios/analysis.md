# 验证码与重发渠道切换

Oportun，iOS App，截图 10。H5 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/b2b11970-4bfe-4b54-9e77-66896e34b5c3.webp)

## 用途与归类

输入来电验证码，重试或切换短信。auth → verification → otp-with-resend-and-channel-switch。

## 布局顺序

上部 → 验证 → 底部

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 上部 | Enter code、接收来电说明、遮蔽号码、Change | 知道验证目标并换号码 | 码位前 |
| 验证 | 六个码位、Call me again、Switch to SMS verification | 输入或重发 | 码位成排，后接两个辅助动作 |
| 底部 | Submit | 提交验证码 | 贴底 |

## 可复用细节

重发与换渠道位于相同验证步骤。

## 待验证

真实资金、协议提交、账户与设备授权结果需通过实机确认。
