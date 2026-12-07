# Build Logs

Vercel Web，web，截图 129。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/c5b34d9a-bdf7-467c-922c-78acd755c907.webp)

## 用途与归类

对照构建输出、缓存与部署状态。工具页 → 部署日志 → 输出窗口与部署状态。

## 布局顺序

标题 → 日志窗 → 状态折叠 → 工具条

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 日志窗 | Preparing build / Compiling application / Build completed | 核对构建过程的事件顺序 | 等宽日志纵向排列，时间与事件沿同一列对齐 |
| 状态折叠 | Deployment Summary / Assigned Custom Domains | 按状态展开工作记录 | 各状态占一整行容器，可展开查看细节 |
| 工具条 | Runtime Logs / Deployment Settings | 查找切换或编辑操作 | 常用操作在一行内排列 |

## 可复用细节

等宽日志纵向排列，时间与事件沿同一列对齐。各状态占一整行容器，可展开查看细节。常用操作在一行内排列。

## 待验证

项目、图表、日志和模型结果为静态示意。域名用示例，凭据与访问令牌值留空。实际部署、计费、监控查询和成员管理待验证。
