# Questions and answers

Google Maps Web，桌面画面（队列来源标为 android），截图 168。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/3bb3d459-178c-409b-b6b1-0db3e46cf9e6.webp)

## 用途与归类

查看未回答和已回答问题并提问。地点 → 问答 → 左栏问题列表与地图。

## 布局顺序

侧栏 → 列表 → 快捷 → 地图

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 侧栏 | Questions and answers | 截图可见 | 独立于主画布，可纵向阅读 |
| 列表 | Others are asking / Answered questions | 截图可见 | 在所属栏内随区块纵向排列 |
| 快捷 | Answer / Ask a question | 可选入口 | 在所属栏内随区块纵向排列 |
| 地图 | Location | 截图可见 | 主画布在侧栏旁，可容纳多个地图标记 |

## 可复用细节

主画布持续显示，左栏集中承载当前任务的输入和记录。

## 待验证

HTML 使用静态地图占位。实时数据、筛选行为和外部跳转待验证。
