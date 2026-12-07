# What is the LED indicator doing?

Philips Hue iOS，iOS App，截图 90。H5 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/d1a5569b-ef75-4d27-9550-c63a23befe63.webp)

## 用途与归类

按指示灯状态进入对应排查。devices。

## 布局顺序

标题 → 单选 → 链接

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 单选 | Off / Pulsing purple / Blue / Blinking red quickly | 截图可见区块 | 可选值分行显示，通过标记识别当前值 |
| 链接 | LED is doing something else | 操作入口，点击结果待验证 | 次要动作与主内容分开显示 |

## 可复用细节

可选值分行显示，通过标记识别当前值。次要动作与主内容分开显示。

## 待验证

HTML 使用通用样式，设备标识、IP 地址、位置、账户和图片均采用占位。设备发现、控制、定位和自动化行为待验证。
