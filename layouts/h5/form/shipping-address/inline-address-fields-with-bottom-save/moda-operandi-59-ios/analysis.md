# 配送地址录入表单与保存

Moda Operandi，iOS App，截图 59。H5 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/d2d9dcd7-0087-40a9-bec3-9261d7b9bec9.webp)

## 用途与归类

新增供结账使用的配送地址。form → shipping-address → inline-address-fields-with-bottom-save。

## 布局顺序

顶部 → 主体 → 底部

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 顶部 | Add Shipping Address、返回 | 确认当前表单 | 窄标题栏独立 |
| 主体 | First Name、Last Name、Phone Number、Country or region、Address、City、State、Zip Code | 填写收件资料 | 字段整宽逐行排列 |
| 底部 | Save | 保存地址 | 通宽底栏按钮 |

## 可复用细节

60 为输入完成后弹出地址建议确认。

## 待验证

截图之外的交互、业务校验和响应式行为待验证。
