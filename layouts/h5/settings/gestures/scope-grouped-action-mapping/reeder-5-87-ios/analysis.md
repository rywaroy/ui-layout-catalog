# 按上下文分组的手势映射

Reeder 5，iOS App，截图 87。H5 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/ee10a7a6-54bb-4bea-8ac7-69797a785080.webp)

## 用途与归类

设置文章列表与阅读器中的手势行为。settings → gestures → scope-grouped-action-mapping。

## 布局顺序

顶部 → 文章列表 → 文章阅读

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 顶部 | Gestures、返回 | 定位手势设置 | 在列表前 |
| 文章列表 | Swipe right、Swipe left、Pull from Bottom、当前动作 | 配置每种手势 | 区块内每行显示映射 |
| 文章阅读 | Pull to next/previous | 启用跨文章切换 | 独立开关 |

## 可复用细节

手势绑定按其生效的页面划分。

## 待验证

实际同步、外部授权和设置保存的结果需实机确认。
