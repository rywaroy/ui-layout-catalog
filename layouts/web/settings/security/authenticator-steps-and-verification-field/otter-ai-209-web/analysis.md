# 双重验证设置步骤

Otter，web，截图 209。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/2d3a7ef6-f5a3-48c1-bc24-82f09231503e.webp)

## 用途与归类

查看验证器步骤并提交验证码。settings → security → authenticator-steps-and-verification-field。

## 布局顺序

配置 → 验证

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 配置 | Two-factor Authentication、Authentication app、配置步骤、二维码、密钥位置 | 了解如何连接验证器 | 步骤纵列，扫码图位于中段 |
| 验证 | 六位验证码、Cancel、Continue | 验证配置 | 表单位于步骤下方 |

## 可复用细节

175 和 207 为关闭状态及方式选择步骤。HTML 的二维码为不可扫描占位，不包含真实密钥和验证码。

## 待验证

截图可确认布局。实际交互、权限及提交规则有待验证。
