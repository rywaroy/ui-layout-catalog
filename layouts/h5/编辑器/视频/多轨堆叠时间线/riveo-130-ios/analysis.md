# Layered timeline

Riveo iOS，iOS App，截图 130。H5 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/98ab1b04-717b-4280-9756-a8986b8d3d2a.webp)

## 用途与归类

检查不同叠加层、字幕和媒体的时间位置。编辑器 → 视频 → 多轨堆叠时间线。

## 布局顺序

标题 → 画布 → 快捷 → 轨道 → 快捷

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 画布 | Composited frame | 截图可见区块或入口 | 视频画布居中，上下留出工具和时间线区域 |
| 快捷 | Play / Undo / Redo | 截图可见区块或入口 | 同一任务内的相关入口共用一行 |
| 轨道 | Text layer / Filter layer / Effect layer / Video thumbnails | 截图可见区块或入口 | 片段沿共同时间轴排布，轨道以行分层 |
| 快捷 | Text / Music / Adjustments / AI Brush / Shapes | 截图可见区块或入口 | 同一任务内的相关入口共用一行 |

## 可复用细节

视频画布居中，上下留出工具和时间线区域。同一任务内的相关入口共用一行。片段沿共同时间轴排布，轨道以行分层。

## 待验证

照片、模板、波形和编辑轨道均为示意。播放器无媒体源，视频渲染、AI 生成、订阅及导出行为待验证。
