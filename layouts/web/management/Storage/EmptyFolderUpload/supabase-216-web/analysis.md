# Storage · Upload to folder

Supabase Web，web，截图 216。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/27a697f1-89c9-4d3c-921b-95acba1bc29f.webp)

## 用途与归类

在文件夹空态直接找到拖放上传入口。Management → Storage → EmptyFolderUpload。

## 布局顺序

标题 → 左·目录 → 中·目录 → 右·筛选 → 右·上传 → 右·动作

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 左·目录 | All Buckets / Configuration / Policies | 从同组条目查找管理入口 | 各条目逐行排列 |
| 中·目录 | Selected bucket / Selected folder | 从同组条目查找管理入口 | 各条目逐行排列 |
| 右·筛选 | Reload / View as / Sort by | 切换选项、视图或检查设备 | 行内控件集中排列 |
| 右·上传 | Drop your files here | 提供本地文件 | 上传区与说明放在同一内容单元 |
| 右·动作 | Upload files / Create folder | 操作当前页面或进入下一步 | 按钮聚集在下方或内容末端 |

## 可复用细节

各条目逐行排列。行内控件集中排列。上传区与说明放在同一内容单元。按钮聚集在下方或内容末端。

## 待验证

HTML 使用静态表格、图表与示意数据。真实密钥、用户身份、地址、连接串和查询内容留空或使用文字占位。查询执行、写入和外部身份连接行为待验证。
