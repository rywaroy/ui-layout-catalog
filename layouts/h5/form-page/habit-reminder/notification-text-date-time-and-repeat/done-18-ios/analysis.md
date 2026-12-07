# Create Reminder

Done，iOS App，截图 18。H5 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/1b480b22-b61b-4b2a-a3b9-16dbcde8a234.webp)

## 用途与归类

配置习惯提醒文案、日期、时间和周期。表单页 → 创建提醒 → 文案字段、日期时间和重复。

## 布局顺序

标题与完成 → 文案 → 日期时间轮 → 重复选项

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 文案 | Reminder Text 与占位 | 填写通知的话语 | 文本框在第一组 |
| 时间 | Select Date & Time、日期、小时、分钟及 AM／PM | 指定触发时间 | 并列滚轮 |
| 周期 | None、Daily、Weekdays、Weekly、Monthly、Yearly | 重复调度 | 短胶囊分两行 |

## 可复用细节

HTML 使用日期与时间原生控件。

## 待验证

重复规则和通知授权状态待验证。
