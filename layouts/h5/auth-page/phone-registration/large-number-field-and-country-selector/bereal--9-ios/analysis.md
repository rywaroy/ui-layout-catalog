# 手机号注册引导

BeReal，iOS App，截图 9。H5 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/5d4cabc5-43d2-48c3-b0d2-8aff41e3b359.webp)

## 用途与归类

输入手机号继续创建账户。auth-page → phone-registration → large-number-field-and-country-selector。

## 布局顺序

品牌 → 步骤提示 → 区号与号码 → 条款与继续

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 步骤说明 | Create your account using your phone number | 确认创建账号用途 | 直接引出输入控件 |
| 输入 | +65、Your phone | 选择区号并输入号码 | 区号按钮与输入同行 |
| 底部 | Privacy Policy、Terms of Service、Continue | 阅读条款或继续 | 空值时继续按钮呈灰色 |

## 可复用细节

5 是同流程的姓名步骤。HTML 保留原生输入控件，键盘由设备显示。

## 待验证

截图未覆盖的交互及后续状态需另行验证。
