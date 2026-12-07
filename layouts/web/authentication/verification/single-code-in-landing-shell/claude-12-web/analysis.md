# 邮件验证码与原入口外壳

Claude，web，截图 12。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/ceaf3c09-02a5-4ee9-b6d3-125fc3193355.webp)

## 用途与归类

填写验证码以核实邮箱。authentication → verification → single-code-in-landing-shell。

## 布局顺序

上部 → 主体 → 下方

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 上部 | 产品标题、品牌导航 | 保持认证入口上下文 | 标题居中 |
| 主体 | 邮箱提示、verification code、Verify Email Address | 输入邮件中的代码 | 单个输入框和确认按钮纵排 |
| 下方 | 产品说明及常见问题 | 返回产品阅读 | 保持原着陆页宽度和顺序 |

## 可复用细节

输入和确认被限制在产品标题下的窄卡中。

## 待验证

截图以外的控件行为和响应式布局待验证。
