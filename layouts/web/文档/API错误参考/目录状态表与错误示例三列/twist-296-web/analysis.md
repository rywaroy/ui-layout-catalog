# Errors

Twist Web，web，截图 296。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/c97abc60-14ba-450c-9b27-31383f65f377.webp)

## 用途与归类

查找 API 错误含义及对应响应示例。文档 → API错误参考 → 目录状态表与错误示例三列。

## 布局顺序

产品顶栏与内容区，内容含独立辅助列 → 侧栏 → 表格 → 代码

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 侧栏 | Authentication · Errors · Rate limits | 可见信息或操作 | 与主工作区并排放置 |
| 表格 | Status,Description,HTTP status / Example code,Invalid request,400 | 可见信息或操作 | 数据按统一列轴对齐 |
| 代码 | {"error":"Example error response"} | 可见信息或操作 | 等宽内容区支持长代码横向阅读 |

## 可复用细节

与主工作区并排放置。数据按统一列轴对齐。等宽内容区支持长代码横向阅读。

## 待验证

账号、团队成员、消息、附件图片及请求错误采用示例。通知、发送、权限和搜索行为待验证。
