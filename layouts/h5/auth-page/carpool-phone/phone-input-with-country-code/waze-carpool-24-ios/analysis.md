# 拼车手机号验证

Waze Carpool，iOS App，截图 24。H5 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/f92f5479-a071-463e-b97c-0cde43211cf5.webp)

## 用途与归类

提交联系电话以收取验证码。auth-page → carpool-phone → phone-input-with-country-code。

## 布局顺序

返回与图示 → 联系和隐私说明 → 区号及号码 → 下一步

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 说明 | Verify your phone number、联系用途和隐私说明 | 理解验证目的 | 在字段前 |
| 输入 | US (+1)、Phone number | 选区号和输入号码 | 同行控件 |
| 操作 | Next | 提交验证请求 | 空值时置灰 |

## 可复用细节

截图为系统数字键盘打开，HTML 保留原生电话输入。

## 待验证

截图外的交互和下一步状态需要另行验证。
