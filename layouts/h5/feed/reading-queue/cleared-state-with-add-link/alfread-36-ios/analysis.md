# 读完队列后的完成状态与添加入口

Alfread，iOS App，截图 36。H5 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/da6d2303-b6fa-4df4-be2c-446f07e94da6.webp)

## 用途与归类

确认当前没有剩余文章并添加更多。feed → reading-queue → cleared-state-with-add-link。

## 布局顺序

顶部 → 中心 → 底部

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 顶部 | 活动图标、队列页点、排序 | 保持阅读上下文 | 页头 |
| 中心 | 勾号、You’re all caught up!、add more articles | 查看完成状态或重新填充 | 居中缩小 |
| 底部 | 四项导航 | 切换模块 | 固定 |

## 可复用细节

无内容时不再显示文章预览和归档控制，中心增加补充入口。

## 待验证

实际服务同步、订阅、阅读记录和提醒权限需实机确认。
