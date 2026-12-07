# 嵌入游戏的宽画布与平台控制条

YouTube，web，截图 166。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/0eed91af-a204-4710-abb2-29657f1ceede.webp)

## 用途与归类

启动一款小游戏并调整平台播放选项。games → player → wide-embedded-stage-and-controls。

## 布局顺序

画布 → 平台控制

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 画布 | 游戏画面、关卡及 Tap to start | 进入游戏 | 舞台横跨内容栏 |
| 平台控制 | View all Playables、音量、全屏、收藏、更多 | 管理嵌入体验 | 工具条分开置于画布外 |

## 可复用细节

HTML 只表达画布结构和启动入口，使用通用游戏占位。

## 待验证

单图支持可见结构，推荐规则、付款、发布及播放器交互待验证。
