# 提示词优化输入、进度与结果

Cohere，web，截图 136。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/31555133-923c-4874-9790-550f5f2bc9d9.webp)

## 用途与归类

提交提示词并查看优化进展。workbench → prompt → optimization-form-status-and-results。

## 布局顺序

上部 → 工作区 → 输出

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 上部 | Prompt Tuner、Tune、Run history | 切换优化与记录 | 标题后标签 |
| 工作区 | 初始评分状态、Stop、Prompt to optimize、Configuration、Optimize Prompt | 输入与运行 | 状态行位于输入之前 |
| 输出 | Results、完成提示 | 查看结果 | 下方独立区 |

## 可复用细节

过程状态和结果分布于输入框上下。

## 待验证

模型调用、权限、表单提交和计费结果需实机确认。
