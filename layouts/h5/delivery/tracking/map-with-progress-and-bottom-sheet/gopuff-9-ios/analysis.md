# 配送追踪：地图、步骤及剩余时间

Gopuff，iOS App，截图 9。H5 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/e2ba7f17-0cac-43e4-8d7c-abbdc630912a.webp)

## 用途与归类

查看订单处于哪一环节以及送达预估。delivery → tracking → map-with-progress-and-bottom-sheet。

## 布局顺序

顶部 → 地图 → 底部

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 顶部 | 订单进度图标、时间范围、Order details、Packing now | 核对配送进程 | 窄条叠于地图上方 |
| 地图 | 街区和配送点 | 查看配送位置 | 地图占绝大部分画布 |
| 底部 | Hurry! Continue adding?、剩余计时 | 查看追加资格 | 下部独立卡 |

## 可复用细节

底部白色区是配送主界面附属区，地图仍占主任务区域。

## 待验证

截图之外的地址匹配、库存、优惠和支付行为待验证。
