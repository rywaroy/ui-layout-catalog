# Add verification code

Glovo iOS，iOS App，截图 83。H5 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/a1870842-432d-4702-b148-1b0565872194.webp)

## 用途与归类

录入短信验证码或选择电话验证。Auth → Phone → VerificationSlotsAndCallAction。

## 布局顺序

标题 → 数字槽 → 提示 → 按钮 → 底栏

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 数字槽 | SMS verification code | 填入短信验证码 | 独立等宽输入格横向排列 |
| 提示 | Your code has been sent | 识别当前操作对应的信息 | 以浅色条与主要内容区分 |
| 按钮 | Call me now | 打开对应操作 | 动作以按钮呈现 |
| 底栏 | Done | 推进当前任务 | 主要按钮在末端独占一行 |

## 可复用细节

独立等宽输入格横向排列。以浅色条与主要内容区分。动作以按钮呈现。主要按钮在末端独占一行。

## 待验证

商品照片、地图、插图与费用使用静态示意，地址、手机号、付款资料和短信验证码留空。
