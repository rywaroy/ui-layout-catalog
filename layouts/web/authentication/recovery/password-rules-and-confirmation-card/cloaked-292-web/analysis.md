# 重设密码、规则校验及确认字段

Cloaked，web，截图 292。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/1c2b6c9e-2158-4772-828a-fbb1eaf205b2.webp)

## 用途与归类

输入新密码和重复确认值。authentication → recovery。

## 布局顺序

主体上部 → 主体 → 下部

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 主体上部 | Set a new password | 定位重设步骤 | 窄卡居中 |
| 主体 | New password、规则列表、Confirm new password | 按规则填写并确认 | 规则直接连接到新密码字段 |
| 下部 | Set a new password | 提交更改 | 提交按钮跟在重复确认后 |

## 可复用细节

密码字段为静态空输入。

## 待验证

依据截图可见区域判断任务。所有凭据、身份资料与联系方式均为占位，处理结果需在产品中核对。
