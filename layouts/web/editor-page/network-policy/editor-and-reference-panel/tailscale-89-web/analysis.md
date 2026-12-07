# Access Controls

Tailscale，web，截图 89。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/514d5556-b49a-48ed-9ebd-2d9ad92bbb98.webp)

## 用途与归类

检查策略文本并预览变更。编辑页 → 访问策略 → 主编辑器与参考侧栏。

## 布局顺序

导航 → 标题及说明 → 编辑模式标签 → 左编辑器、右参考 → 保存

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 主区 | Edit file、Preview changes、Preview rules、带行号的文本编辑器 | 编辑和预览 | 宽列承载长行 |
| 侧栏 | Docs、Tailscale SSH、Funnel 等参考分区 | 文档与设置入口 | 较窄独立列 |
| 下方 | Save、Discard changes | 保存与放弃 | 靠编辑器左边 |

## 可复用细节

布局示例采用无效示意文本，只表现编辑器与参考区关系。

## 待验证

预览的切换方式及保存失败状态待验证。
