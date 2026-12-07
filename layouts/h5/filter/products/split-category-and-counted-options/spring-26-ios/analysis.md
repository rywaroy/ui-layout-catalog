# 商品筛选类别与带计数的多选项

Spring，iOS App，截图 26。H5 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/8e0240e7-7853-4f82-b780-bd3938c7befb.webp)

## 用途与归类

按类目、尺码和价格筛选商品。filter → products → split-category-and-counted-options。

## 布局顺序

顶部 → 左列 → 右列 → 底部

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 顶部 | Refine、关闭、Reset | 进入或清除筛选 | 独立页头 |
| 左列 | Category、Size、Price 和选中指示 | 切换过滤维度 | 窄栏 |
| 右列 | XS、S、M、L、件数与勾选 | 选具体条件 | 单列对齐 |
| 底部 | Show results | 查看匹配结果 | 贴底 |

## 可复用细节

27 切换到价格维度，主布局相同。

## 待验证

实际购物、支付、返现和账户保存结果需实机确认。
