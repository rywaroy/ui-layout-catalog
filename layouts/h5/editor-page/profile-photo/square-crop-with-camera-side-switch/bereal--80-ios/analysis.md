# 头像取景裁剪

BeReal，iOS App，截图 80。H5 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/dd4a8bae-17a1-473c-809e-3d845e7736e2.webp)

## 用途与归类

从双摄照片选择一侧并确认裁剪。editor-page → profile-photo → square-crop-with-camera-side-switch。

## 布局顺序

顶部换侧提示 → 带方形选区的照片 → 取消和选取

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 说明 | Double tap to switch side | 切换主照和副照 | 置于预览上方 |
| 裁剪区 | 原图与较亮方形区域 | 核对裁剪范围 | 遮罩突出方形区域 |
| 底部 | Cancel、Choose | 取消或确认使用 | 位于预览之后 |

## 可复用细节

截图的可视选区突出头像将保留的画面。

## 待验证

截图未覆盖的交互及后续状态需另行验证。
