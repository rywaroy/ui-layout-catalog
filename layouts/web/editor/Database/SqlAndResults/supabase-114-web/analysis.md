# SQL editor

Supabase Web，web，截图 114。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/6a1b91c3-1b3f-4205-a437-c2bee4f0d920.webp)

## 用途与归类

在查询列表旁对照编辑器和执行结果区域。Editor → Database → SqlAndResults。

## 布局顺序

标题 → 左·字段 → 左·目录 → 右·代码 → 右·导航 → 右·结果 → 右·动作

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 左·字段 | Search queries | 填写、查找或发送内容 | 字段标签紧贴输入框 |
| 左·目录 | New query / Private / Favorites / Sample query | 从同组条目查找管理入口 | 各条目逐行排列 |
| 右·代码 | SQL editor placeholder | 定位查询、请求数据或示例输出 | 等宽占位文字位于独立区域 |
| 右·导航 | Results / Explain / Chart / Export | 切换模块 | 导航标签集中排列 |
| 右·结果 | Query result placeholder | 识别当前状态或等待条件 | 将状态标题与补充文字居中排列 |
| 右·动作 | Run | 操作当前页面或进入下一步 | 按钮聚集在下方或内容末端 |

## 可复用细节

字段标签紧贴输入框。各条目逐行排列。等宽占位文字位于独立区域。导航标签集中排列。将状态标题与补充文字居中排列。按钮聚集在下方或内容末端。

## 待验证

HTML 使用静态表格、图表与示意数据。真实密钥、用户身份、地址、连接串和查询内容留空或使用文字占位。查询执行、写入和外部身份连接行为待验证。
