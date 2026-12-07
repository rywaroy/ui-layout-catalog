# View contract

Square Web，web，截图 209。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/bdf9edf3-7865-45e5-82f3-e1f2b06f437f.webp)

## 用途与归类

通读客户合同，核对条款和签名位置后完成。Contracts → Client → DocumentAndSignature。

## 布局顺序

标题 → 提示 → 票据 → 字段 → 动作

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 提示 | Signature is required | 读取补充说明或状态 | 提示独占一行并使用强调底色 |
| 票据 | Service agreement / Business and recipient details / Terms / Signatures | 核对对外单据的内容 | 单据在独立纸张画幅内按阅读顺序编排 |
| 字段 | Recipient initials / Recipient name / Recipient signature / Date signed | 填写、查找或发送内容 | 字段标签紧贴输入框 |
| 动作 | Finish and Send | 操作当前页面或进入下一步 | 按钮聚集在下方或内容末端 |

## 可复用细节

提示独占一行并使用强调底色。单据在独立纸张画幅内按阅读顺序编排。字段标签紧贴输入框。按钮聚集在下方或内容末端。

## 待验证

HTML 使用静态表格、图表和预览。账号、身份、支付资料和验证码留空，二维码采用不可扫描的文字占位。
