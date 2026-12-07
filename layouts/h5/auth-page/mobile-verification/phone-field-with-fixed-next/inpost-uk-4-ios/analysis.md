# 手机号验证

InPost UK，iOS App，截图 4。H5 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/d128ca0e-b03b-4df4-9973-a36d22b8359e.webp)

## 用途与归类

输入手机号以接收验证码。auth-page → mobile-verification → phone-field-with-fixed-next。

## 布局顺序

返回与应用名称 → 输入说明 → 国码和号码 → 下一步

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 头部 | The InPost app、返回 | 回到上一步 | 独立于输入区 |
| 表单 | Enter your mobile phone number、发送验证码说明、+44、Mobile number | 输入手机号 | 国码与号码并排 |
| 底部 | Next | 进入验证 | 截图为空值禁用状态，键盘由设备显示 |

## 可复用细节

单一输入任务可突出号码控件，底部操作与输入区保持分离。

## 待验证

截图以外的交互或后续页面需要另行验证。
