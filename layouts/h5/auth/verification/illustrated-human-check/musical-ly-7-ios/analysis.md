# 带插图的人机验证步骤

musical.ly，iOS App，截图 7。H5 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/5a3276f7-610b-4e18-a4db-65d8de97969a.webp)

## 用途与归类

完成注册的人机校验。auth → verification → illustrated-human-check。

## 布局顺序

上部 → 说明和校验

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 上部 | 关闭、机器人插画 | 定位验证任务 | 主体居中 |
| 说明和校验 | human or robot?、I’m not a robot | 确认并完成验证 | 说明接外部校验组件 |

## 可复用细节

示意 HTML 用复选框表达组件位置。

## 待验证

播放、录制、消息发送及账户操作的实际结果需实机确认。
