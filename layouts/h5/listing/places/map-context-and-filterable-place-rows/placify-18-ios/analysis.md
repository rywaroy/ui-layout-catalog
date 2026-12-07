# 地图下的地点列表与区域筛选

Placify，iOS App，截图 18。H5 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/f85602a0-af11-43bb-98e5-7a39b0476f20.webp)

## 用途与归类

查看当前地图的地点并按地区或类别过滤。listing → places → map-context-and-filterable-place-rows。

## 布局顺序

上部 → 工具 → 候选

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 上部 | 地图、定位、加号 | 保持空间上下文 | 地图占上区 |
| 工具 | Places、数量、Created、All Regions、All Cities、All Categories | 排序筛选 | 列表前多项筛选 |
| 候选 | 名称和地址 | 打开保存地点 | 纵向列表 |

## 可复用细节

67 为自定义地图视图中的同一列表。

## 待验证

真实地图检索、距离、导入、设备权限及同步行为需实机确认。
