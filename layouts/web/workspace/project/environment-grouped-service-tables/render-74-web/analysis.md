# 项目内按环境分组的服务表

Render，web，截图 74。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/55b309c2-df47-4933-8cef-9df07b80f3d6.webp)

## 用途与归类

查看生产及其他环境下的服务，并创建资源。workspace → project → environment-grouped-service-tables。

## 布局顺序

顶部 → 主区

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 顶部 | 项目名称、环境上下文、添加环境 | 导航环境 | 项目级工具栏 |
| 主区 | Production、Staging、服务状态、创建服务 | 按环境识别资源 | 每种环境对应一组表或空态 |

## 可复用细节

70 的生产环境为空，仍使用同组环境布局。

## 待验证

配置提交、构建状态、权限和计费需在产品中核实。
