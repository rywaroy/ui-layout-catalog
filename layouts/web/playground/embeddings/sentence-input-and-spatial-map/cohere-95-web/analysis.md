# 向量化输入和空间分布图

Cohere，web，截图 95。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/7cb22f21-7be5-4488-8fff-178379615d1d.webp)

## 用途与归类

比较输入句子的向量分布。playground → embeddings → sentence-input-and-spatial-map。

## 布局顺序

主区 → 图表 → 右栏

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 主区 | Embed、例句、Input、Output | 录入语句并查看结果 | 上输入下结果 |
| 图表 | 分组散点、局部浮动文本 | 检查相近句子 | 深色坐标区域 |
| 右栏 | Model、Truncate、Run、Clear | 配置向量化 | 参数侧栏 |

## 可复用细节

输出类型为点位分布，悬浮信息保留于原图。

## 待验证

模型调用、权限、表单提交和计费结果需实机确认。
