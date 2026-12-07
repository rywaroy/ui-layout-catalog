# 数据查询侧栏

Equals，web，截图 36。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/9ddf684d-2c6a-4912-9ef8-42a34f864561.webp)

## 用途与归类

在电子表格中组织连接查询条件。编辑页 → 表格数据查询 → 网格和查询配置栏。

## 布局顺序

应用菜单工具条 → 左网格与底部标签、右查询配置

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 工作表 | 行列号、选中单元格、Sheet1 | 数据目标 | 网格宽列且标签贴底 |
| 查询栏 | Google BigQuery、Dataset、Table、Columns、Filter、Sort、Limit、Run Query | 查询选项和动作 | 纵排字段，运行区靠下 |
| 反馈 | Query Error、did not return any results | 当前查询提示 | 按钮上方行内显示 |

## 可复用细节

截图 34、35 有引导气泡和菜单。代表图保留无遮挡配置栏，同时注明当前为错误反馈。

## 待验证

查询条件跳转、返回结果和错误清除机制待验证。
