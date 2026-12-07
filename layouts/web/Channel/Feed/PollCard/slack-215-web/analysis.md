# #design · Poll

Slack Web，web，截图 215。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/552dfbe8-37ef-4996-8909-25ce796e688d.webp)

## 用途与归类

在频道消息流中查看投票题及选项。Channel → Feed → PollCard。

## 布局顺序

标题 → 左·列表 → 右·消息 → 右·单选 → 右·字段

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 左·列表 | Channels / # design / Direct messages | 按条目定位内容或选择渠道 | 相关条目逐行堆叠 |
| 右·消息 | Design discussion / A poll was posted | 回顾会话内容 | 消息按顺序排布在会话区域 |
| 右·单选 | Option A / Option B | 从互斥选项中选择 | 选项与对应单选控件逐项对齐 |
| 右·字段 | Message #design | 填写、查找或发送内容 | 字段标签紧贴输入框 |

## 可复用细节

相关条目逐行堆叠。消息按顺序排布在会话区域。选项与对应单选控件逐项对齐。字段标签紧贴输入框。

## 待验证

HTML 为静态布局参考。成员、消息、媒体、记录及统计数据为示意，验证码、付款和密码字段留空。提交、协作、管理和支付动作待验证。
