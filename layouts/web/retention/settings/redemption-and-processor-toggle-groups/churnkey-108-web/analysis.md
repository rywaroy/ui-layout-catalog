# 取消流程策略与计费行为设置

Churnkey，web，截图 108。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/5f4475e9-40ed-46cd-baea-c91b594e96fe.webp)

## 用途与归类

配置兑换间隔、识别方式和订阅取消规则。retention → settings → redemption-and-processor-toggle-groups。

## 布局顺序

兑换策略 → 托管 → 计费

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 兑换策略 | Offer Redemption Settings、两个等待数值输入 | 限制优惠使用频率 | 说明左侧，数值右侧 |
| 托管 | Managed Flow Settings、邮件识别开关、Save Changes | 配置客户身份识别 | 独立分段 |
| 计费 | Stripe Settings、Proration、End of Term 和解除暂停 | 定义订阅行为 | 开关逐行右对齐 |

## 可复用细节

109 下滚到计费服务及方案和文案区。

## 待验证

截图可确认结构，权限、发送、发布和数据统计行为待验证。
