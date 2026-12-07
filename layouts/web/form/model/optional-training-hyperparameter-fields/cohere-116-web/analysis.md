# 微调超参数数值配置

Cohere，web，截图 116。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/4c6fef85-33b5-4953-bc90-ea44a8ba1257.webp)

## 用途与归类

设置训练轮数、学习率和早停等参数。form → model → optional-training-hyperparameter-fields。

## 布局顺序

上部 → 字段 → 动作

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 上部 | Back to models、Hyperparameters、Optional | 定位调整范围 | 表单标题之前 |
| 字段 | train_epochs、learning_rate、batch size、early stopping、基模型 | 设置各数值 | 参数名和值逐行对齐 |
| 动作 | Start training、Back | 开始或返回 | 底部右侧 |

## 可复用细节

数值字段构成训练配置的主体。

## 待验证

模型调用、权限、表单提交和计费结果需实机确认。
