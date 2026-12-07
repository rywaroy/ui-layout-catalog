# 身份验证渠道与遮蔽联系方式

Marcus by Goldman Sachs，iOS App，截图 78。H5 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/3baeff24-9f16-41b0-be90-84302a3a24d6.webp)

## 用途与归类

选择短信或邮箱接收一次性验证码。auth → verification → channel-choice-with-masked-destinations。

## 布局顺序

顶部 → 主区 → 渠道

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 顶部 | 返回 | 离开验证 | 位于上缘 |
| 主区 | Verify your access、验证码说明 | 理解选择用途 | 渠道列表上方 |
| 渠道 | Text、Email、遮蔽手机号或邮箱、箭头 | 指定接收渠道 | 两行链接 |

## 可复用细节

验证码输入在下一步。

## 待验证

实际账户授权、资金提交、文件载入与身份验证需实机确认。
