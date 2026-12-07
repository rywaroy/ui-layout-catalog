# 短信验证码与重发信息

Shelf，iOS App，截图 96。H5 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/d2239c2b-8091-4447-9c88-4a23e1a9b2f0.webp)

## 用途与归类

填写发给手机的一次性验证码。auth → verification → segmented-sms-code-and-resend。

## 布局顺序

上部 → 输入 → 底部

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 上部 | Enter the code we sent、已发送号码 | 识别验证目标 | 标题与号码紧邻 |
| 输入 | 独立码位、Resend、Check your messages | 输入或重新获取 | 码位横排，说明紧接其后 |
| 底部 | 数字键盘 | 录入数字 | 系统键区 |

## 可复用细节

验证码输入使用数字键盘。

## 待验证

真实媒体搜索、平台连接、分享权限和保存结果需实机确认。
