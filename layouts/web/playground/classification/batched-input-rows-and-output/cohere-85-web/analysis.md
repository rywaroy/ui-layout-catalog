# 批量分类输入与输出控制

Cohere，web，截图 85。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/67dfe08c-29e6-4389-b135-7b49b9f2d471.webp)

## 用途与归类

提交多条待分类文本并检查结果。playground → classification → batched-input-rows-and-output。

## 布局顺序

中央 → 右侧 → 下部

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 中央 | Input、多条编号短问句、Add input | 加入待分类条目 | 连续输入行 |
| 右侧 | Model、Run、Clear | 控制调用 | 固定参数栏 |
| 下部 | Output | 查看预测 | 深色输出窗 |

## 可复用细节

88 为相同输入列表的运行中状态。

## 待验证

模型调用、权限、表单提交和计费结果需实机确认。
