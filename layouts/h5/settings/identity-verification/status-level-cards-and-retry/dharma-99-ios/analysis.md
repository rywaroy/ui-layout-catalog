# 身份验证进度：分级卡及重试

Dharma，iOS App，截图 99。H5 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/5640b9ae-a2e1-490e-90db-b74d5360cd76.webp)

## 用途与归类

查看已有验证级别和失败项目。settings → identity-verification → status-level-cards-and-retry。

## 布局顺序

状态卡 → 限制和动作

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 状态卡 | Level 1、Verification Failed、完成标记 | 复核验证级别和结果 | 多状态用独立同尺寸卡 |
| 限制和动作 | Deposit from、Deposit limit、Withdraws、Try again | 理解功能范围及重试 | 值对齐，重试只在失败卡底 |

## 可复用细节

卡片分别展示通过和失败，失败项下方有再次尝试动作。

## 待验证

截图之外的验证、链上执行、定价和账户行为待验证。预览金额及身份均为示例。
