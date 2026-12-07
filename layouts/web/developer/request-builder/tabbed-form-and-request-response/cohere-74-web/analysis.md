# 请求构建器与请求响应检查窗

Cohere，web，截图 74。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/cddc2a86-5fb3-4954-ba32-cf2cee8e0953.webp)

## 用途与归类

设置 API 请求参数并查看请求和响应。developer → request-builder → tabbed-form-and-request-response。

## 布局顺序

顶部 → 左栏 → 右栏

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 顶部 | API request builder、Chat、Classify、Embed、Generate | 切换请求类型 | 模式条 |
| 左栏 | Chat API、Basic、Advanced、Documents、Tools、Connectors | 配置请求字段 | 标签与表单 |
| 右栏 | Python、Node、curl、Request、Response | 检查代码及结果 | 分上下窗格 |

## 可复用细节

请求预览和响应区域独立于左侧参数。

## 待验证

模型调用、权限、表单提交和计费结果需实机确认。
