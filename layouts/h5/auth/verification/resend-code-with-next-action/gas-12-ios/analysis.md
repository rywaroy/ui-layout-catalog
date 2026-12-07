# 验证码输入与重新发送

Gas，iOS App，截图 12。H5 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/8d4bd530-e724-4335-843e-e8900a9fd842.webp)

## 用途与归类

核对接收号码、输入验证码或请求重发。auth → verification → resend-code-with-next-action。

## 布局顺序

中央 → 下部

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 中央 | We sent you a code、接收号码、Code | 核对信息并验证 | 说明和代码在同一内容列 |
| 下部 | Resend、Next | 管理验证流程 | 重发先于继续按钮 |

## 可复用细节

与前一步不同，重发操作紧靠提交前。

## 待验证

网络、系统授权、账户和投票结果需在产品中验证。
