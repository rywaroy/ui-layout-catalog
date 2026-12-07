# 双重验证的分步设置

Webflow，web，截图 393。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/800cd686-cae3-4c5c-99ab-02844df89ea6.webp)

## 用途与归类

按步骤查看验证器、备用码和校验输入的布局。account → two-factor → setup-steps-with-qr-placeholder-and-code-field。

## 布局顺序

准备 → 凭证与校验

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 准备 | Install authentication app、Scan QR code | 定位验证方式和绑定步骤 | 编号步骤逐个纵排 |
| 凭证与校验 | Secure backup codes、Authentication code、Confirm code | 保存恢复凭据并校验 | 备份和验证码分别独立 |

## 可复用细节

二维码、配置密钥、备份码和验证码均以占位代替。

## 待验证

截图支持可见布局，发布、保存、权限和付款结果待验证。
