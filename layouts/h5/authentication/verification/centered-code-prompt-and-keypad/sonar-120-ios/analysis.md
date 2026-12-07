# 短信验证码与重新发送

Sonar，iOS App，截图 120。H5 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/51b99d81-41bd-4d59-8fb9-0ae3a3156e55.webp)

## 用途与归类

输入收到的数字验证码。authentication → verification → centered-code-prompt-and-keypad。

## 布局顺序

顶部 → 中部 → 下部

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 顶部 | 返回 | 返回上一步 | 左侧 |
| 中部 | Enter the code sent to、目标号码 | 核对验证目的 | 提示居中 |
| 下部 | Resend Code、验证码输入、数字键盘 | 重发或输入 | 重发先于输入，输入紧贴键盘 |

## 可复用细节

以示例号码替代截图中的收件号码。

## 待验证

截图外的行为与响应式变化待验证。
