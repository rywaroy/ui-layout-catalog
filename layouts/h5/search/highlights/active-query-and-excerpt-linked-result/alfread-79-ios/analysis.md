# 摘录搜索与关联原文

Alfread，iOS App，截图 79。H5 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/75abbb79-4dcc-4b13-a33c-831c328d40c3.webp)

## 用途与归类

寻找符合关键词的摘录并查看所属文章。search → highlights → active-query-and-excerpt-linked-result。

## 布局顺序

上部 → 结果 → 底部

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 上部 | Highlights、查询词、Cancel | 编辑搜索 | 在结果之前 |
| 结果 | 文章缩略、标题、来源、标色引文 | 定位对应摘录 | 文章行与摘录绑定 |
| 底部 | 键盘 | 继续输入 | 系统层 |

## 可复用细节

摘录是查询主体，文章卡用于补充出处。

## 待验证

实际服务同步、订阅、阅读记录和提醒权限需实机确认。
