# 多测试用例结果网格

Claude，web，截图 149。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/f9f7b11e-49f5-4cca-953a-22ddfc8b612a.webp)

## 用途与归类

横向比较多组输入和输出。workspace → prompt-evaluation → test-case-grid-with-results。

## 布局顺序

顶部 → 主体 → 底部

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 顶部 | Evaluate、Run Remaining | 运行余下测试 | 操作在顶部右侧 |
| 主体 | 测试输入、各版本／结果列、可滚动的长文本 | 比较不同用例输出 | 表格每列具有独立标题 |
| 底部 | 添加或导入用例等工具 | 管理测试用例 | 与结果区分层 |

## 可复用细节

5 展示同一评估表格中的多组内容。

## 待验证

截图以外的控件行为和响应式布局待验证。
