# 六位验证码与重发入口

Mozi，iOS App，截图 16。H5 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/4ef3a7f4-1432-4b9b-8508-9cf6466e6678.webp)

## 用途与归类

验证手机号并在需要时重发验证码。auth → verification → six-cell-code-and-resend。

## 布局顺序

顶部 → 中部 → 底部

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 顶部 | 进度、We just texted you, what’s the code? | 说明输入内容 | 问题位于进度条下 |
| 中部 | 六个验证码格、Resend code | 输入或重发 | 等宽格横排 |
| 底部 | 返回、下一步 | 更正号码或继续 | 导航贴底 |

## 可复用细节

每一位等宽，重发位于同组输入下。

## 待验证

提交权限、可见范围和流程后续状态需实机核实。
