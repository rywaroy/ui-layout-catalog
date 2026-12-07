# 恢复码展示与保存确认

WeTransfer，iOS App，截图 82。H5 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/7f155795-59a2-49ff-95cf-260325dcf9a8.webp)

## 用途与归类

记录恢复码并确认已保存。auth → multifactor → recovery-code-with-saved-acknowledgement。

## 布局顺序

上方 → 主体 → 底部

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 上方 | 恢复码用途说明 | 理解无法使用设备时的恢复方式 | 居中短文 |
| 主体 | 恢复码、I have safely recorded this code | 记录并显式确认 | 提示码、复选框顺序排列 |
| 底部 | Next | 进入完成页 | 与确认项邻近 |

## 可复用细节

使用掩码标记示例位置。

## 待验证

上传下载、权限、时间限制与认证结果需在产品中验证。
