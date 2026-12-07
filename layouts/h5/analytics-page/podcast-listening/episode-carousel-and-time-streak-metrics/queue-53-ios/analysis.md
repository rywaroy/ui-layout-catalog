# 播客收听数据

Queue，iOS App，截图 53。H5 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/628df7d0-7fd5-4106-aa26-47b1f6250aad.webp)

## 用途与归类

查看较长的已听完单集、累计时长及收听连续天数。analytics-page → podcast-listening → episode-carousel-and-time-streak-metrics。

## 布局顺序

入口 → 长单集 → 时长 → 连续记录

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 入口 | Show All Favorite Podcasts | 访问常听播客排行 | 在内容上方 |
| 长单集 | Longest Finished Episodes、时长、题名、节目名 | 比较已听完单集 | 采用横向卡片 |
| 时长 | Total Listening Time、小时数、日周月卡 | 了解累计收听量 | 位于卡片下方 |
| 连续记录 | Listening Streak、连续天数、刻度 | 查看收听频率 | 55 显示后段 |

## 可复用细节

54 为横向切换单集卡。统计预览使用虚构数据。

## 待验证

截图之外的手势和后续操作需通过实际交互验证。
