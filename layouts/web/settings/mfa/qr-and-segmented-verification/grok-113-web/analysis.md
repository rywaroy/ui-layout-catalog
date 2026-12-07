# 多因素认证设备绑定：二维码与验证码

Grok，web，截图 113。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/b4f099e7-b026-4062-9621-e36cab2edf8f.webp)

## 用途与归类

扫码并输入一次性口令以添加认证器。settings → mfa → qr-and-segmented-verification。

## 布局顺序

导航 → 主体

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 导航 | Security、Multi-factor authentication、Add device | 定位新增设备流程 | 沿用账号侧栏 |
| 主体 | 二维码、One time password、Name、Add authenticator | 扫码、验证及命名 | 控制集中在同一表单 |

## 可复用细节

二维码、分段输入、设备名称和主按钮竖直堆叠。

## 待验证

截图之外的提交、流式更新与响应式行为待验证。
