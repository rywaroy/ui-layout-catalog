# 密码找回：邮箱、验证和发送

SavvyCal，web，截图 175。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/086563fd-b888-40cf-b501-254a988285a5.webp)

## 用途与归类

请求密码重置邮件。authentication → password-reset → email-verification-and-send。

## 布局顺序

题头 → 控件

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 题头 | Reset my password、标志 | 定位操作 | 居中小型认证列 |
| 控件 | Email、人机验证、Send instructions、Log in | 提交或返回 | 同列上下堆叠 |

## 可复用细节

认证列聚焦单一字段，人机验证位于发送之前。

## 待验证

截图之外的同步、发送、保存与实际预约行为待验证。
