# 月度支出上限与使用进度

Cohere，web，截图 166。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/e024c258-f371-4c97-a5dd-7a75dc633c1e.webp)

## 用途与归类

核对上限、已用金额并修改或移除。billing → limit → current-cap-progress-and-edit-actions。

## 布局顺序

顶部 → 主体 → 操作

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 顶部 | Billing & Usage、Spending Limit | 定位限额 | 同级标签 |
| 主体 | Monthly spending limit、Monthly limit、当前金额 | 查看上限及用途 | 摘要在进度上方 |
| 操作 | Edit limit、Remove | 修改限额 | 进度下方 |

## 可复用细节

159 是同一限额页尚未设上限的状态。

## 待验证

模型调用、权限、表单提交和计费结果需实机确认。
