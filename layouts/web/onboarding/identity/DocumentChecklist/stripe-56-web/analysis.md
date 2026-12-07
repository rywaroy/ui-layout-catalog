# ID verification

Stripe Web，web，截图 56。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/3ff09194-d836-42dd-9c48-1a8d569dd241.webp)

## 用途与归类

查看待处理的证件和身份核验入口。Onboarding → Identity → DocumentChecklist。

## 布局顺序

标题 → 提示 → 正文 → 列表 → 动作

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 提示 | Additional information requested | 读取补充说明或状态 | 提示独占一行并使用强调底色 |
| 正文 | Proof of identity document | 阅读说明和操作提示 | 以独立段落呈现 |
| 列表 | Required document / Why this document is needed | 按条目定位内容或选择渠道 | 相关条目逐行堆叠 |
| 动作 | Start verification / Cancel | 操作当前页面或进入下一步 | 按钮聚集在下方或内容末端 |

## 可复用细节

提示独占一行并使用强调底色。以独立段落呈现。相关条目逐行堆叠。按钮聚集在下方或内容末端。

## 待验证

HTML 使用静态表格、图表和预览。标识、账号、身份、卡号与端点使用空白或文字占位，编程区仅展示静态结构。实际付款、账户配置和回调行为待验证。
