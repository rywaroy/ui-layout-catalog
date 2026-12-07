# 公交线路搜索与候选分组

Citymapper，iOS App，截图 63。H5 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/b42e7efa-8912-433e-bbf8-cb65695ef12e.webp)

## 用途与归类

通过编号或名称查找具体公交线路。search → transit → route-query-and-headway-groups。

## 布局顺序

顶部 → 候选 → 下部

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 顶部 | Find a bus、搜索输入 | 查询线路 | 标题下 |
| 候选 | Within 5 mins / Within 15 mins、线路号、终到站及方向 | 选择路线 | 按等待区间分组 |
| 下部 | 键盘 | 继续输入 | 系统层 |

## 可复用细节

结果实体为线路，按班次窗口分组。

## 待验证

实时定位、时刻、票价、导航和账户操作需实机确认。
