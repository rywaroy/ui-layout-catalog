# Image Viewer

Perplexity，web，截图 103。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/8b6c48fd-e130-4412-82c3-b6d6e698ec2f.webp)

## 用途与归类

查看大图并沿邻近缩略图切换其他结果。viewer-page → image-preview-with-related-thumbnails。

## 布局顺序

顶栏 → 主体

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 顶栏 | 查询标题、Regenerate、关闭 | 返回或重新生成 | 最上沿 |
| 主体 | 选中图、相关缩略图 | 查看及切换 | 主图宽列和右侧网格 |

## 可复用细节

全幅阅图目的地把选中图和相关缩略图分栏，大图比例可独立保留。

## 待验证

截图支持可见结构。检索、生成、跨页面状态和权限行为待验证。
