# 离线传输提示与重试操作

WeTransfer，iOS App，截图 35。H5 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/7ff737ce-ee39-462e-842c-d0cc6c074efa.webp)

## 用途与归类

恢复网络后重试未完成的传输。transfer → status → offline-recovery-with-retry。

## 布局顺序

顶部 → 中央 → 底部

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 顶部 | Cancel | 终止当前尝试 | 操作位于右上 |
| 中央 | 0%、You’re offline、联网说明 | 确认失败原因 | 环形进度和短文居中 |
| 底部 | Try again | 恢复传输 | 固定整行按钮 |

## 可复用细节

与进度页共用中央区域，增加可恢复的重试操作。

## 待验证

上传下载、权限、时间限制与认证结果需在产品中验证。
