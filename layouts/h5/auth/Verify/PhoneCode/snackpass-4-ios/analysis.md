# What's the code?

Snackpass iOS，iOS App，截图 4。H5 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/5f7f0c54-6d62-40b0-ba9e-faa6f4efea1e.webp)

## 用途与归类

填写短信验证码或返回更换手机号。Auth → Verify → PhoneCode。

## 布局顺序

标题 → 字段 → 正文 → 按钮

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 字段 | Verification code | 输入或查找信息 | 字段标签和输入区纵向相接 |
| 正文 | We sent a code to your phone. | 阅读说明 | 按阅读顺序显示在对应操作之前或之后 |
| 按钮 | Use a different number / Next | 执行主要与次要操作 | 在同一操作区域分组排列 |

## 可复用细节

字段标签和输入区纵向相接。按阅读顺序显示在对应操作之前或之后。在同一操作区域分组排列。

## 待验证

HTML 使用静态菜品、地图、头像和礼卡示意。金额用占位符，联系方式、验证码和银行卡输入留空。点单、支付、赠礼和投票动作待验证。
