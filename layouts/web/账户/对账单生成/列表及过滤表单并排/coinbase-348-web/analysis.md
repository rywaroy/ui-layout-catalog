# Statements

Coinbase Web，web，截图 348。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/cf5018dd-fcff-4ad2-9a1f-1a4f94d4751b.webp)

## 用途与归类

选择资产、交易类型、时间和导出格式。账户 → 对账单生成 → 列表及过滤表单并排。

## 布局顺序

主要内容和辅助面板并列。 标题 → 数据表 → 侧栏 → 选择 → 按钮

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 数据表 | Statement/Format / Transactions/HTML PDF CSV | 比较各记录的对应属性 | 字段以列对齐，每条记录独占一行 |
| 侧栏 | Generate custom statement | 查看相关导航、推荐或上下文 | 把辅助内容组织在窄列中 |
| 选择 | Asset / Transaction Type / Date / Format | 录入一组受控取值 | 各字段带选择控件并按表单分组 |
| 按钮 | Generate | 可见入口 | 同一组操作沿共同边线排列 |

## 可复用细节

字段以列对齐，每条记录独占一行。把辅助内容组织在窄列中。各字段带选择控件并按表单分组。同一组操作沿共同边线排列。

## 待验证

行情和金额采用静态示例，用户资料、地址和密钥标识均使用占位内容。
