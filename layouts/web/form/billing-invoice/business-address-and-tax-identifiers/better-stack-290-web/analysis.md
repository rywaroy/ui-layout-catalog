# 发票抬头、地址与税务信息表单

Better Stack，web，截图 290。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/e9275e00-97a0-41d9-b438-32ead44a8090.webp)

## 用途与归类

补充个人或公司发票资料。form → billing-invoice → business-address-and-tax-identifiers。

## 布局顺序

上部 → 主区 → 尾部

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 上部 | Configure invoice details、个人或公司选项 | 选择抬头类型 | 明确单选区 |
| 主区 | Company name、Billing email、Street、City、State、Country、Company Identification Number、VAT | 填写地址和税务字段 | 长短字段分组 |
| 尾部 | Additional invoice notes | 添加备注 | 多行输入 |

## 可复用细节

表单以发票地址和税务字段为主。

## 待验证

真实告警、运行数据、保存、集成和付款结果需实机确认。
