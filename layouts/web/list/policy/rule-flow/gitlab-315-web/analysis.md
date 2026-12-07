# 升级策略条件流程列表

GitLab，web，截图 315。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/27341498-c1e6-496c-b22f-0c0e71eb424e.webp)

## 用途与归类

浏览策略及其中按顺序排列的条件与动作。list → policy → rule-flow。

## 布局顺序

主区标题 → 策略表头 → 规则行

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 主区标题 | Escalation policies | 识别策略模块 | 位于策略集合上方 |
| 策略表头 | Severe Issues、编辑与删除图标 | 展开及管理策略 | 在规则前 |
| 规则行 | If alert is not acknowledged in 2 mins、THEN email on-call user in schedule Project A | 读取条件、时限及动作 | 从左到右 |

## 可复用细节

以上区块可作为布局骨架，操作入口按各区块所列顺序布置。

## 待验证

仅依据截图记录可见状态，后续交互与响应式行为待验证。
