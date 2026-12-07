# Cortex Playground

Snowflake，web，截图 3。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/218717f4-4359-4cd4-a597-2e02546895b3.webp)

## 用途与归类

输入系统提示与问题并阅读模型输出。chat → ai-playground-prompt-and-output。

## 布局顺序

上下文 → 回答与输入

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 上下文 | Completions、模型、角色、Warehouse | 选择使用环境 | 顶部 |
| 回答与输入 | 输出、View Code、System Prompt、提示词 | 阅读与提交 | 输出占主列，输入位于下部 |

## 可复用细节

模型及历史输出在上，系统指令和本轮输入集中在下方。

## 待验证

截图支持可见结构。权限、运行状态、计费和跳转行为待验证。
