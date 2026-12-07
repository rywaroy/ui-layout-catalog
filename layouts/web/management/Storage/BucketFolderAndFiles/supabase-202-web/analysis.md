# Storage · File browser

Supabase Web，web，截图 202。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/c2f23e40-03d4-4f7e-9f5a-fd042bd01361.webp)

## 用途与归类

在存储桶、文件夹和文件栏之间定位对象。Management → Storage → BucketFolderAndFiles。

## 布局顺序

标题 → 左·目录 → 中·目录 → 右·筛选 → 右·表格 → 右·动作

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 左·目录 | All Buckets / Configuration / Policies | 从同组条目查找管理入口 | 各条目逐行排列 |
| 中·目录 | Selected bucket / Selected folder | 从同组条目查找管理入口 | 各条目逐行排列 |
| 右·筛选 | Reload / View as / Sort by | 切换选项、视图或检查设备 | 行内控件集中排列 |
| 右·表格 | Files,Name,Type,Size | 横向比较记录字段 | 表头与相应数据列对齐 |
| 右·动作 | Upload file / Create folder | 操作当前页面或进入下一步 | 按钮聚集在下方或内容末端 |

## 可复用细节

各条目逐行排列。行内控件集中排列。表头与相应数据列对齐。按钮聚集在下方或内容末端。

## 待验证

HTML 使用静态表格、图表与示意数据。真实密钥、用户身份、地址、连接串和查询内容留空或使用文字占位。查询执行、写入和外部身份连接行为待验证。
