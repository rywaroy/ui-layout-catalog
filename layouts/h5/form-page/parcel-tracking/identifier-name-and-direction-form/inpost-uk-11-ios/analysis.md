# 添加包裹追踪

InPost UK，iOS App，截图 11。H5 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/489b457f-00af-4f72-9a71-fcd7d1a3c848.webp)

## 用途与归类

登记包裹号码、名称和收发方向。form-page → parcel-tracking → identifier-name-and-direction-form。

## 布局顺序

返回与标题 → 编号和名称 → 方向选择 → 追踪

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 编号 | Parcel number、最少 13 字符提示 | 填写追踪号 | 为首个必填字段 |
| 名称 | Parcel name、Optional、字符计数 | 填写自定义名称 | 跟随编号 |
| 方向 | Sending、Receiving | 单选寄或收 | 位于字段之后 |
| 操作 | Track | 提交追踪 | 截图未满足条件时置灰 |

## 可复用细节

13 展示名称已填和操作可用状态。这里是添加追踪，截图未覆盖购买寄件服务流程。

## 待验证

截图以外的交互或后续页面需要另行验证。
