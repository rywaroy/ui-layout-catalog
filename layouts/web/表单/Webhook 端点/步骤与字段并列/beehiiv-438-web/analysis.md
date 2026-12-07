# New Endpoint

beehiiv Web，web，截图 438。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/0c397c11-f037-44a0-981c-40192538d4bb.webp)

## 用途与归类

登记 Webhook 并查看后续配置步骤。表单 → Webhook 端点 → 步骤与字段并列。

## 布局顺序

左侧用于分类切换，右侧内容在同一标题下沿纵向排布。 主要区块为导航（API）、表单（Enabled）、步骤（Details）。

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 导航 | API、Webhooks、Imports | 切换可见栏目 | 栏目入口与当前内容分区 |
| 表单 | Enabled、Endpoint URL、Description | 按字段标签逐项输入 | 标签在上，控件沿同一列对齐 |
| 步骤 | Details、Events、Review | 查看配置进度 | 当前步骤与后续步骤依次排列 |
| 按钮 | Next、Cancel | 可见入口 | 同一组操作沿共同边线排列 |

## 可复用细节

分类与设置内容的区块关系见上表。页面优先呈现API，随后可定位到Next。

## 待验证

截图范围之外的导航、保存反馈及窄屏行为待验证。HTML 中的指标和媒体使用占位。
