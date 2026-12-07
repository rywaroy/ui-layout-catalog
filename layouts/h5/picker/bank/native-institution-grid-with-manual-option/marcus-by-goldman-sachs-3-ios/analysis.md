# 银行机构网格和手动连接入口

Marcus by Goldman Sachs，iOS App，截图 3。H5 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/28cb8c59-f392-4754-8b77-e3789e8201c0.webp)

## 用途与归类

搜索或选择需关联的银行机构。picker → bank → native-institution-grid-with-manual-option。

## 布局顺序

上部 → 内容 → 底部

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 上部 | Add account、外部验证说明、Find my institution | 查找银行 | 搜索前有连接说明 |
| 内容 | 银行标识网格及 Add using my account and routing number instead | 选择机构或手动录入 | 三列后接替代入口 |
| 底部 | 安全说明 | 核对共享范围 | 页脚 |

## 可复用细节

37 是第三方连接器里的相同机构选择骨架，列数和品牌排列不同。

## 待验证

实际账户授权、资金提交、文件载入与身份验证需实机确认。
